[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-bakubaka-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/bakubaka)

<div align="center">

<img src=".github/assets/teatube-icon.png" alt="TeaTube icon (provisional)" width="140">

# TeaTube

**Community video for the Wii U: YouTube, Twitch, PeerTube, Odysee, BitChute and the Internet Archive in one app.**

*Planning stage. No code yet.*

</div>

## What it will be

TeaTube is a planned native Wii U app (Aroma) that brings several video platforms together in one place, instead of a separate app for each. It will be built on the playback engine of [CoffeeFlix](https://github.com/Roastedd/CoffeeFlix), like its sister app [TeaWii](https://github.com/BakuretsuBaka/TeaWii) (movies, series and anime).

Planned:

- **One search across platforms**, with each result showing where it comes from.
- **Subscriptions without accounts**: follow creators from any platform, stored on your SD card, merged into one feed.
- **Optional platform sign-ins** where a platform supports it, for example to bring your existing subscriptions.
- **Creator pages, livestreams** where supported, **history and playlists**.
- **Smooth playback** with the Wii U's hardware video decoder, on the TV or the GamePad.
- **Later:** saving videos to the SD card, where that's allowed.

Platforms, roughly in planned order: YouTube and Twitch (already in CoffeeFlix), then PeerTube, Internet Archive, Odysee and BitChute. Each one is checked first for a usable, permitted way in and for video formats the Wii U can play. Support may be partial and will be documented honestly.

Not planned: comments, posting, chat or messaging; movie/series catalogues (that's TeaWii); music, radio, podcasts, books or games. No extra server or computer is needed.

## Plan

- [ROADMAP.md](ROADMAP.md): phases and acceptance gates
- [SHARED_ENGINEERING.md](SHARED_ENGINEERING.md): engineering rules shared with TeaWii
- [CLAUDE.md](CLAUDE.md) and [FIRST_SESSION.md](FIRST_SESSION.md): instructions for the development sessions

These documents call the two apps "Cinema" (TeaWii) and "Community Video" (TeaTube). They are a starting plan, not a finished audit: each phase is checked against the real code before it begins.

## Status

Not started. TeaWii is being developed first; TeaTube will start from the then-current CoffeeFlix code once TeaWii has proven out the playback side.

## License

When development starts this repository will contain CoffeeFlix code, and TeaTube will then be distributed under CoffeeFlix's terms: the PolyForm Noncommercial License 1.0.0, with Roastedd's required copyright notice. This README and the icon are the only content for now.

TeaTube is not affiliated with or endorsed by Nintendo, the CoffeeFlix project, or any platform it connects to.
