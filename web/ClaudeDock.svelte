<script>
  // CLAUDE DOCK: the same chat as ClaudePage, embeddable on every page of a host site. Put it once in
  // the host's root layout; it stays mounted across client-side navigation, so the conversation and
  // its scroll position survive moving between pages.
  //   closed -> a round launcher button, bottom right
  //   popup  -> a floating chat window over the page, bottom right (full screen on a phone)
  //   side   -> pinned as a full-height panel on the right (wide screens), resizable from its left
  //             edge; the page makes room for it (body margin), so nothing is hidden behind it
  // State and width are per browser (localStorage). Closing unmounts ClaudePage, which stops its polling.
  import { onMount, onDestroy, tick } from "svelte";
  import ClaudePage, { PAGE_MARK } from "./ClaudePage.svelte";
  // HOST CONTRACT: ClaudePage's three props, plus
  export let pgrst;
  export let getToken;
  export let refreshToken = null;     // optional, passed to ClaudePage (refresh + retry on 401)
  export let isAdmin;
  export let hidden = false;          // host hides the dock, e.g. on its full-page claude route
  export let storageKey = "claude_ui_dock";
  /** @type {{ pattern: RegExp, render: (m: RegExpExecArray) => Node | null }[]} */
  export let renderers = [];         // ClaudePage's rendering plug-ins, passed through
  // keyboard toggle (closed <-> the last open mode), e.g. "Ctrl+Backquote", "Alt+Shift+KeyK"; false = none.
  // Modifiers + a KeyboardEvent.code, so it is the physical key in any layout (Hebrew too). The default is
  // free in browsers and most sites (Ctrl+` toggles a side panel in VS Code too) and types no character,
  // so it also works while focus is in a text field, including the chat's own.
  export let hotkey = "Ctrl+Backquote";
  // OPTIONAL presence tracking (needs the claude_session SQL): heartbeats to api.claude_presence -- one on
  // the first load as an admin, one per in-app navigation, one every 30 s while the tab is visible. Rows:
  // api.claude_sessions (ClaudeSessions.svelte renders them).
  export let presence = false;

  // whether open/closed is remembered for the whole site ("site", the default) or per page ("page": each
  // path keeps its own mode, so the chat can stay open on one page and closed on the others). The page is
  // `pageKey` when the host passes one (e.g. SvelteKit's page.url.pathname, exact on client navigation),
  // else location.pathname, re-read every second. The panel width is site-wide either way.
  /** @type {"site" | "page"} */
  export let openState = "site";
  /** @type {string | null} */
  export let pageKey = null;
  // the host's full-page chat route. A click anywhere on the page on a link to <chatPath>#m<id> (a message
  // permalink) opens the dock on that message and highlights it, instead of leaving the page; the dock's 🔗
  // copies such links. null = links navigate as usual.
  export let chatPath = "/claude";
  // optional: this agent's running conversation summary (ClaudePage shows a "📋 summary" link in the header)
  export let summaryUrl = null;

  const SIDE_MIN = 1000;              // narrower than this, "side" falls back to the popup
  let mode = "closed";                // closed | popup | side
  let w = 440;
  let last = "popup";                 // the open mode the hotkey and launcher return to
  /** @param {string} k */
  const read = (k) => { try { return JSON.parse(localStorage.getItem(k) ?? "{}"); } catch { return {}; } };
  ({ w = 440 } = read(storageKey));
  let path = typeof location === "undefined" ? "" : location.pathname;
  $: pkey = openState === "page" ? (pageKey ?? path) : null;
  /** @param {string | null | undefined} k */
  const slot = (k) => (k == null ? storageKey : `${storageKey}:page:${k}`);
  /** @type {string | null | undefined} */
  let loadedFor;
  $: if (pkey !== loadedFor) { loadedFor = pkey; ({ mode = "closed", last = "popup" } = read(slot(pkey))); }
  $: if (mode !== "closed") last = mode;
  $: try {
    if (loadedFor == null) localStorage.setItem(storageKey, JSON.stringify({ mode, w, last }));
    else {
      localStorage.setItem(slot(loadedFor), JSON.stringify({ mode, last }));
      localStorage.setItem(storageKey, JSON.stringify({ ...read(storageKey), w }));
    }
  } catch {}

  $: keys = parseHotkey(hotkey);
  $: hint = keys ? String(hotkey).replace(/Backquote/, "`").replace(/Key([A-Z])|Digit(\d)/g, "$1$2") : "";
  function parseHotkey(h) {
    if (!h) return null;
    const parts = String(h).split("+").map((x) => x.trim());
    const code = parts.pop();
    const mods = new Set(parts.map((x) => x.toLowerCase()));
    return { code, ctrl: mods.has("ctrl"), alt: mods.has("alt"), shift: mods.has("shift"), meta: mods.has("meta") };
  }
  function onKey(e) {
    if (off || !keys || e.repeat || e.code !== keys.code || e.ctrlKey !== keys.ctrl || e.altKey !== keys.alt
        || e.shiftKey !== keys.shift || e.metaKey !== keys.meta) return;
    e.preventDefault();
    mode = mode === "closed" ? last : "closed";
  }

  let vw = typeof window === "undefined" ? 0 : window.innerWidth;
  const onResize = () => (vw = window.innerWidth);
  // never shown to non-admins, whatever the host passes (the API refuses them anyway). Re-checked every
  // second: isAdmin() reads the host's session, which can change (sign in / out) without any prop changing.
  let admin = false;
  const checkAdmin = () => { try { admin = !!isAdmin(); } catch { admin = false; } if (location.pathname !== path) path = location.pathname; presenceTick(); };
  let presStarted = false, presUrl = null, presTimer;
  function presencePing(load) {
    try {
      fetch(`${pgrst}/rpc/claude_presence`, { method: "POST", keepalive: true,
        headers: { "Content-Type": "application/json", Authorization: `Bearer ${getToken()}` },
        body: JSON.stringify({ p_url: location.pathname, p_load: load }) }).catch(() => {});
    } catch {}
  }
  function presenceTick() {          // runs every second with checkAdmin: first load + navigations
    if (!presence || !admin || typeof location === "undefined") return;
    if (!presStarted) { presStarted = true; presUrl = location.pathname; presencePing(true); }
    else if (location.pathname !== presUrl) { presUrl = location.pathname; presencePing(false); }
  }
  let adminTimer;
  /** @type {any} */
  let chat;                          // the mounted ClaudePage (bind:this), for show(id)
  // A permalink clicked on the host page: open the dock (popup, or the side panel if that was last) and show the
  // message. Plain left clicks only: ctrl/cmd/shift/middle click still open /claude in a new tab or window.
  /** @param {MouseEvent} e */
  async function onLinkClick(e) {
    if (off || !chatPath || e.defaultPrevented || e.button !== 0 || e.metaKey || e.ctrlKey || e.shiftKey || e.altKey) return;
    const a = /** @type {Element|null} */ (e.target instanceof Element ? e.target.closest("a[href]") : null);
    if (!a) return;                  // target=_blank too: hosts and the chat open every link in a new tab
    let u;
    try { u = new URL(/** @type {HTMLAnchorElement} */ (a).href, location.href); } catch { return; }
    const m = u.hash.match(/^#m(\d+)$/);
    if (!m || u.origin !== location.origin || u.pathname.replace(/\/$/, "") !== chatPath.replace(/\/$/, "")) return;
    e.preventDefault();
    if (mode === "closed") mode = last;
    for (let i = 0; i < 20 && !chat; i++) await tick();
    chat?.show(m[1]);
  }
  // browser-only setup in onMount, so hosts that server-render can mount the dock without a browser gate
  onMount(() => {
    checkAdmin();
    adminTimer = setInterval(checkAdmin, 1000);
    presTimer = setInterval(() => { if (presence && admin && presStarted && !document.hidden) presencePing(false); }, 30000);
    addEventListener("resize", onResize);
    addEventListener("keydown", onKey);
    document.addEventListener("click", onLinkClick, true);
  });
  $: off = hidden || !admin;
  $: shown = off ? "closed" : mode === "side" && vw < SIDE_MIN ? "popup" : mode;

  // SIDE makes room on the page itself: a margin on <html> works for any host layout, sticky headers included
  $: if (typeof document !== "undefined") {
    const root = document.documentElement;
    root.style.setProperty("--claude-dock-w", `${w}px`);
    root.classList.toggle("claude-docked", shown === "side");
  }
  onDestroy(() => {
    if (typeof window === "undefined") return;
    removeEventListener("resize", onResize);
    removeEventListener("keydown", onKey);
    document.removeEventListener("click", onLinkClick, true);
    clearInterval(adminTimer);
    clearInterval(presTimer);
    document.documentElement.classList.remove("claude-docked");
  });

  function grab(e) {
    const move = (m) => (w = Math.round(Math.min(Math.max(innerWidth - m.clientX, 320), innerWidth * 0.7)));
    const up = () => { removeEventListener("pointermove", move); removeEventListener("pointerup", up); document.body.style.userSelect = ""; };
    document.body.style.userSelect = "none";   // no text selection while dragging
    addEventListener("pointermove", move);
    addEventListener("pointerup", up);
    e.preventDefault();
  }
</script>

{#if shown === "closed"}
  {#if !off}
    <button class="cui-launch" on:click={() => (mode = last)}
            title={hint ? `Chat with Claude (${hint})` : "Chat with Claude"} aria-label="Chat with Claude" aria-keyshortcuts={hint || undefined}>💬</button>
  {/if}
{:else}
  <aside class="cui-dock {shown}" style:--w="{w}px" aria-label="Claude chat">
    {#if shown === "side"}
      <div class="grip" role="separator" aria-orientation="vertical" aria-label="Resize the Claude panel" on:pointerdown={grab}></div>
    {/if}
    <div class="ctl">
      {#if vw >= SIDE_MIN}
        <button on:click={() => (mode = shown === "side" ? "popup" : "side")}
                title={shown === "side" ? "Float as a popup" : "Pin to the side of the page"}>{shown === "side" ? "⧉" : "◨"}</button>
      {/if}
      <button on:click={() => (mode = "closed")} title={hint ? `Close (${hint})` : "Close"} aria-label="Close">×</button>
    </div>
    <!-- every message says which page it was sent from: the session cannot see the viewer's screen;
         the viewer can, so the dock does not echo it back in the bubbles -->
    <ClaudePage bind:this={chat} permalinkBase={chatPath} {pgrst} {getToken} {refreshToken} {isAdmin} {renderers} {summaryUrl} context={() => PAGE_MARK + "\n" + location.href} hideContext title={null} />
  </aside>
{/if}

<style>
  :global(html.claude-docked) { margin-right: var(--claude-dock-w); }
  .cui-launch { position: fixed; right: 1.1rem; bottom: 1.1rem; z-index: 1000; width: 3.2rem; height: 3.2rem;
                border-radius: 50%; border: 0; background: #1e8f4e; color: #fff; font-size: 1.4rem; cursor: pointer;
                box-shadow: 0 4px 14px rgba(0,0,0,.25); padding: 0; }
  .cui-launch:hover { filter: brightness(1.1); }
  .cui-dock { position: fixed; z-index: 1000; background: #fff; display: flex; flex-direction: column; }
  .cui-dock.popup { right: 1.1rem; bottom: 1.1rem; width: min(440px, calc(100vw - 2.2rem)); height: min(680px, calc(100dvh - 2.2rem));
                    border-radius: 12px; overflow: hidden; box-shadow: 0 8px 30px rgba(0,0,0,.28); border: 1px solid #dfe4e8; }
  .cui-dock.side { top: 0; right: 0; bottom: 0; width: var(--w); border-left: 1px solid #dfe4e8; }
  @media (max-width: 600px) {
    .cui-dock.popup { inset: 0; width: auto; height: auto; border-radius: 0; border: 0; }
  }
  /* ClaudePage sizes itself to the viewport (100dvh, 96vw); in the dock it fills the panel instead */
  .cui-dock :global(.wrap) { height: 100%; max-width: none; flex: 1; min-height: 0; }
  /* dock controls float over the top-left of ClaudePage's header (its right side holds its own toggles) */
  .ctl { position: absolute; top: .4rem; left: .4rem; z-index: 2; display: flex; gap: .2rem; }
  .ctl button { border: 1px solid #ddd; background: #fff; color: #555; border-radius: 6px; width: 1.7rem; height: 1.7rem;
                padding: 0; font-size: .95rem; line-height: 1; cursor: pointer; }
  .ctl button:hover { border-color: #1e8f4e; color: #1e8f4e; }
  .cui-dock :global(.wrap > header) { padding-left: 4.4rem; }
  .grip { position: absolute; left: -3px; top: 0; bottom: 0; width: 6px; cursor: col-resize; z-index: 3; }
  .grip:hover { background: #cfe9da; }
</style>
