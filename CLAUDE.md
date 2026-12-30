## Codebase map

CommBadge is a two-way video call and text chat between two people: a static PWA served from GitHub Pages under `/commbadge/`. There is no build step.

- `index.html`: the whole app (markup, CSS and JS in one file). Its sections are Config, State (with diagnostics and the stall watchdog), Camera & mic, Relay servers, Connecting two people, Text chat, Page lifecycle and Embed mode.
- `sw.js`: service worker. `manifest.json`: PWA manifest. `icons/`: app icons.
- **How calls connect:** both people join one Supabase Realtime room (broadcast and presence, no tables) to find each other. Video and audio then flow directly between the phones over WebRTC, or through the Metered relay (TURN) if they can't reach each other.
- **How chat connects:** the same way, but with its own room and its own WebRTC connection, so it works with or without a call. Messages and photos go over that direct connection and are never saved. Photos are shrunk and converted to JPG on the sending phone.
- **The Video tab** of The MurDough Matrix (`Ian-Murtha/murdough-matrix`) shows this app in an iframe at `?embed=1`. Whatever is live here is what that tab loads.

Rules:
- **Version bump:** every release updates the version in three places together: the `version-text` line and `copyDbg()` in `index.html`, and `CACHE` in `sw.js`.
- **Both phones need the same version** when the messages between them change. Unknown message kinds must be ignored, not cause errors.
- **Plain classic script:** no ES modules, because the inline `onclick` handlers need globals.
- **Testing:** there are no automated tests. I test on two phones after each update. Opening the page with `?relay=1` on both phones forces calls and chat through the relay. "Copy diagnostics" during a call copies the connection details.

# Working Agreement

We work in two phases. Never mix them.

## Discuss (default)

- Do NOT write, edit, or delete any files during discussion.
- When I describe a feature or change, respond with options, trade-offs, risks, and questions. Read the existing code as needed so your suggestions fit it.
- Keep proposals concrete: which files or modules would change, and roughly how.
- Wait for me to decide. Do not assume agreement until I say so.
- If a request is ambiguous, ask before proposing.

## Build (only on command)

- Only start building when I say "build" (or a clear equivalent such as "build it" or "go ahead"). Build everything we agreed in this chat.
- First post a short recap (3–6 bullets) of what you are about to build, then go straight to building. Don't wait for confirmation.
- Follow the agreed approach exactly. If you find it won't work, stop and tell me instead of improvising.
- After each change: run the tests/linter if the project has them, then make one git commit for that change with a clear message.

## General

- Prefer small, focused changes. No unrelated refactors.
- Match the existing code style and conventions.
- When a build finishes, summarize what changed per change and flag anything I should review.
