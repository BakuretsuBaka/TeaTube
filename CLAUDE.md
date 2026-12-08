# Claude Code instructions — Community Video

Independent native Wii U community video aggregator derived from CoffeeFlix and inspired by Grayjay's unified experience. Start after Cinema establishes knowledge of the inherited playback architecture. Use a separate repository and original interface.

## Scope

- YouTube, Twitch, Odysee, BitChute, Internet Archive and PeerTube.
- Native built-in integrations only; no Grayjay plugin runtime.
- Unified search, creator subscriptions and feeds; local subscriptions work without accounts, optional platform logins where supported.
- Playback, livestreams where supported, creator pages, local history and playlists. No comments, posting, chat or messaging.
- No movie/series discovery catalogue or unrelated CoffeeFlix features (music, radio, podcasts, ebooks, games etc.).
- Standalone: no mandatory companion server. Authorised SD-card video downloads are a later feature.

Read ROADMAP.md and SHARED_ENGINEERING.md. Stability and actual Wii U performance come before feature count. Reuse existing player and YouTube/Twitch integrations where practical. Audit dependencies before removal. Implement native providers behind a common interface with bounded asynchronous work and isolated failures. Secure optional credentials; never log secrets. Do not use unofficial access as a substitute for supported authentication or promise unsupported services. Respect licence and access requirements.

Preserve Git history and selectively incorporate upstream improvements. Avoid speculative abstractions, unnecessary rewrites, placeholder code and unverified claims. Keep documentation (ARCHITECTURE.md, PROGRESS.md, KNOWN_ISSUES.md, UPSTREAM.md, TESTING.md) current. At session start check state and next milestone; at session end record changes, test outcomes, limitations and next steps. Compilation is not equivalent to hardware verification.
