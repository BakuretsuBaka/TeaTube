# Community Video — development roadmap

## Phase 0 — Baseline (v0.0.1)
Fork current CoffeeFlix upstream, record revision and reproduce build. Review Cinema findings, but verify against this revision. Audit YouTube/Twitch, playback, UI, network, storage and dependencies. Establish hardware smoke tests and upstream strategy.

Gate: reproducible baseline and documented hardware status.

## Phase 1 — Minimal fork (v0.0.2)
Remove unrelated ebook, comic, game, radio, podcast, music, disc, personal media and cinema catalogue functionality as applicable; preserve reusable infrastructure. Retain YouTube/Twitch and native player, controls, graphics, networking. Replace branding independently and keep notices.

Gate: retained video services and remote player do not regress on Wii U.

## Phase 2 — Native provider architecture (v0.1.0)
Adapt YouTube and Twitch to a common provider interface. Standardise video, creator, livestream, pagination and playback models; expose capability flags and structured errors. Keep platform IDs and instance identity (PeerTube) distinct. No JavaScript plugin runtime. Keep requests bounded, cancellable and nonblocking. Allow unsupported capabilities without breaking other providers.

Gate: existing integrations work through the shared interface and one provider can fail independently.

## Phase 3 — Additional platforms (v0.2.0–0.3.0)
Proposed order: PeerTube, Internet Archive, Odysee, BitChute. Audit currently supported APIs, authentication, codec/protocol support and terms before each integration. Prioritise direct compatible playback, search, creator pages and livestreams where available. PeerTube and Internet Archive are proposed early candidates because of accessible APIs; actual order may change following audit. Use authorised sources; do not promise full platform feature parity.

Gate per provider: tested search/browse and playback, graceful unavailable content, bounded retries, no regression in existing providers. Document partial support honestly.

## Phase 4 — Unified experience (v0.4.0)
Aggregate results from enabled providers into unified search and feeds. Show provenance clearly, paginate, rank results predictably and handle partial failures. Implement creator pages, local subscriptions without accounts, merged subscription feed, watch history, favourites/playlists. Avoid cross-platform ID collisions and duplicate items where identity is reliable. Optional platform filters are a proposed UX choice.

Gate: unified search remains responsive with a stalled provider; local subscriptions and history persist across restarts.

## Phase 5 — Optional platform logins
Implement supported platform-specific login flows only where practical; allow existing subscription import/access where APIs permit. Store credentials safely, support logout and expired tokens, preserve account-free usage. No posting, chat, comments or messaging.

Gate: optional account flow tested for supported providers and failure does not compromise local use.

## Phase 6 — Independent design (v0.5.0)
Create an original interface distinct from Cinema. Proposed sections: Home, Search, Subscriptions, Live, History, Playlists, Settings. Unified experience rather than six isolated apps; source filters and provenance remain visible. Design for controller and GamePad, readable TV typography and minimal rendering overhead.

Gate: smooth primary workflows on actual Wii U; no regressions in playback.

## Phase 7 — Stability/release (v0.9.0–1.0.0)
Run shared hardware checklist, additionally test mixed feeds, pagination, disabled providers, unavailable videos and live streams. Verify installation alongside Cinema with distinct identity/storage. Profile memory and performance; document supported services, limitations, licensing and reproducible builds.

Gate: hardware-verified stable release, known blockers documented.

## Phase 8 — Later downloads
Consider authorised SD-card downloads with bounded storage, free-space checks, cancellation, partial file cleanup, clear progress and safe filenames. Not a prerequisite for v1.0. No Grayjay plugin compatibility planned.
