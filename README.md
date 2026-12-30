# Podcasts by Antonio de Castro

Four weekly podcasts by Antonio de Castro — AI researcher and engineer at LIACC, University of Porto.

- **Conscious Machines** — consciousness and AGI: does an intelligent machine need to be a conscious one?
  [Feed](https://ajmcastro.github.io/podcasts/conscious-machines/feed.xml) · [Spotify](https://open.spotify.com/show/16DwBCSEEHAFI33pqWS4E9) · [Apple Podcasts](https://podcasts.apple.com/us/podcast/conscious-machines/id6850897563) · [YouTube](https://www.youtube.com/playlist?list=PLJ7_Yg2kqTJ0) · [TuneIn](https://tunein.com/podcasts/Science--Technology-News/Conscious-Machines-p4889039/)
- **Agents, Unresolved** — the unsolved problems of agentic AI: memory, coordination, evaluation, safety.
  [Feed](https://ajmcastro.github.io/podcasts/agents-unresolved/feed.xml) · [Spotify](https://open.spotify.com/show/2NPUyp39ArLmVm3IbfeVL6) · [Apple Podcasts](https://podcasts.apple.com/us/podcast/agents-unresolved/id6850897896) · [YouTube](https://www.youtube.com/playlist?list=PLM-3gt3SIVJs) · [TuneIn](https://tunein.com/podcasts/Technology-Podcasts/Agents-Unresolved-p4889040/)
- **Torque & Power** — how car engines really work, from first principles to Mazda's Skyactiv-G and Skyactiv-D.
  [Feed](https://ajmcastro.github.io/podcasts/torque-power/feed.xml) · [Spotify](https://open.spotify.com/show/0WBOrHlNAI1s7rw5Qvnxul) · [Apple Podcasts](https://podcasts.apple.com/us/podcast/torque-power/id6853354152) · [YouTube](https://www.youtube.com/playlist?list=PLNCOPp2IkQCw) · [TuneIn](https://tunein.com/podcasts/Technology-Podcasts/Torque--Power-p4889041/)
- **Enceladus Mission Control** — a rover operations mission on Enceladus: autonomy, digital twins and multi-agent systems, told from the ops room.
  [Feed](https://ajmcastro.github.io/podcasts/enceladus-mission-control/feed.xml) · [Spotify](https://open.spotify.com/show/7BeoG6pBgT6oRH0yHx5Noa) · [Apple Podcasts](https://podcasts.apple.com/us/podcast/enceladus-mission-control/id6853543184) · [YouTube](https://www.youtube.com/playlist?list=PLCyxQ86TUPBc) · [TuneIn](https://tunein.com/podcasts/Science--Technology-News/Enceladus-Mission-Control-p4889042/)

---

## About this repository

This repo hosts the self-hosted RSS feeds for all four shows, served via GitHub
Pages at `https://ajmcastro.github.io/podcasts/`. Antonio uploads each new
episode's MP3 himself (see `EPISODE-UPLOAD.md`); Tony then adds the episode to
the show's `feed.xml` and pushes it.

### Why self-hosted feeds exist

The Muse-generated feeds are missing fields the podcast directories require
and that cannot be edited from the Muse side — Apple Podcasts Connect needs an
Artist/Author and a primary Category in the RSS, and Spotify for Creators needs
an Author and an owner Email address. These feeds carry all of them:

- `itunes:author` — Antonio de Castro
- `itunes:owner` — Antonio de Castro, frisky.antonio@gmail.com
- `itunes:category` — Science (Conscious Machines, Enceladus Mission Control),
  Technology (Agents, Unresolved, Torque & Power)
- Series cover art at 1600×1600 (inside Apple's 1400×1400–3000×3000 range)
- A `podcast:transcript` tag per episode, pointing at the episode's transcript
  in that show's `transcripts/` folder

### Layout

```
<show>/            conscious-machines, agents-unresolved,
                   torque-power, enceladus-mission-control
├── feed.xml
├── cover.jpg
├── episodes/      the MP3s
└── transcripts/   one .txt per episode
```

### Base URL — read this before moving anything

Every URL inside the `feed.xml` files is built from one base:

```
https://ajmcastro.github.io/podcasts/
```

One find-and-replace of that string in a `feed.xml` changes every URL at once —
channel link, atom self-reference, cover image, episode GUIDs and enclosures.
Do any such replacement *before* submitting a feed anywhere: **episode GUIDs
must never change after listeners have subscribed.**

Note: GitHub Pages serves files up to 100 MB per file and ~1 GB total for the
site; episodes are ~15 MB each, so there is room for a long archive, but it is
worth remembering as it grows.

### Listings (as of 30 December 2026)

All four shows are listed on Apple Podcasts, Spotify, TuneIn, iHeartRadio,
Podcast Index and Amazon Music, and carried by the aggregators that read those
indexes. All four are also on YouTube, submitted by RSS on
30 December 2026 to Antonio's own channel (Antonio Castro, @AntonioCastro1965),
with the existing episodes uploaded as well and automatic upload of future
episodes. Podcast Addict does not accept content
hosted on github.io at all — its support team confirmed this on 30 December
2026 — so the four shows are not listed there.

### Adding a future episode

1. Antonio copies the episode MP3 into that show's `episodes/` folder, keeping
   its original filename, and adds the transcript as
   `transcripts/<episode-slug>.txt`.
2. Tony adds a new `<item>` **at the top of the item list** in that show's
   `feed.xml` (items are newest-first), following the existing items as a
   template: title, description ending with the "More podcasts from Antonio de
   Castro" cross-promotion footer, pubDate (RFC 822), guid = the episode's URL,
   enclosure with the MP3's exact byte size as `length` and
   `type="audio/mpeg"`, a `podcast:transcript` tag for the transcript,
   `itunes:duration` as MM:SS, `itunes:episode` with the next episode number,
   `itunes:episodeType` full.
3. Tony updates the channel `<lastBuildDate>` to the new episode's date,
   validates the XML, and pushes. GitHub Pages redeploys within a few minutes;
   Apple and Spotify pick up the new episode from the feed on their own
   schedule (usually within hours).
