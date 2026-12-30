# Podcasts by Antonio de Castro

Four weekly podcasts by Antonio de Castro — AI researcher and engineer at LIACC, University of Porto.

- **Conscious Machines** — consciousness and AGI: does an intelligent machine need to be a conscious one?
  [Feed](https://ajmcastro.github.io/podcasts/conscious-machines/feed.xml) · [Spotify](https://open.spotify.com/show/16DwBCSEEHAFI33pqWS4E9) · [Apple Podcasts](https://podcasts.apple.com/us/podcast/conscious-machines/id6850897563)
- **Agents, Unresolved** — the unsolved problems of agentic AI: memory, coordination, evaluation, safety.
  [Feed](https://ajmcastro.github.io/podcasts/agents-unresolved/feed.xml) · [Spotify](https://open.spotify.com/show/2NPUyp39ArLmVm3IbfeVL6) · [Apple Podcasts](https://podcasts.apple.com/us/podcast/agents-unresolved/id6850897896)
- **Torque & Power** — how car engines really work, from first principles to Mazda's Skyactiv-G and Skyactiv-D.
  [Feed](https://ajmcastro.github.io/podcasts/torque-power/feed.xml) · [Spotify](https://open.spotify.com/show/0WBOrHlNAI1s7rw5Qvnxul) · [Apple Podcasts](https://podcasts.apple.com/us/podcast/torque-power/id6853354152)
- **Enceladus Mission Control** — a rover operations mission on Enceladus: autonomy, digital twins and multi-agent systems, told from the ops room.
  [Feed](https://ajmcastro.github.io/podcasts/enceladus-mission-control/feed.xml) · [Spotify](https://open.spotify.com/show/7BeoG6pBgT6oRH0yHx5Noa) · [Apple Podcasts](https://podcasts.apple.com/us/podcast/enceladus-mission-control/id6853543184)

---

# Self-hosted podcast feeds — Conscious Machines & Agents, Unresolved

A publish-ready package of Antonio de Castro's two podcast series, rebuilt as
standard RSS 2.0 feeds (with the iTunes namespace) so they can be listed
publicly in Apple Podcasts, Spotify and every other podcast directory.

Why this exists: the Muse-generated feeds for both shows are missing fields
the directories require and that cannot be edited from the Muse side — Apple
Podcasts Connect needs an Artist/Author and a primary Category in the RSS,
and Spotify for Creators needs an Author and an owner Email address in the
RSS. These self-hosted feeds carry all of them:

- `itunes:author` — Antonio de Castro
- `itunes:owner` — Antonio de Castro, frisky.antonio@gmail.com
- `itunes:category` — Science (Conscious Machines), Technology (Agents, Unresolved)
- Series cover art at 1600×1600 (inside Apple's 1400×1400–3000×3000 range)

## Package layout

```
podcast-feeds/
├── README.md
├── conscious-machines/
│   ├── feed.xml
│   ├── cover.jpg
│   └── episodes/   (4 MP3s)
└── agents-unresolved/
    ├── feed.xml
    ├── cover.jpg
    └── episodes/   (1 MP3)
```

## Assumed base URL — read this first

Every URL inside the two `feed.xml` files is built from one assumed base:

```
https://ajmcastro.github.io/podcasts/
```

That gives:

- Conscious Machines feed: `https://ajmcastro.github.io/podcasts/conscious-machines/feed.xml`
- Agents, Unresolved feed: `https://ajmcastro.github.io/podcasts/agents-unresolved/feed.xml`
- Episode files: `https://ajmcastro.github.io/podcasts/<show>/episodes/<filename>.mp3`
- Cover art: `https://ajmcastro.github.io/podcasts/<show>/cover.jpg`

If the shows end up hosted anywhere else (a different GitHub account, a
custom domain, another static host), **one find-and-replace of
`https://ajmcastro.github.io/podcasts` in both `feed.xml` files changes
every URL at once** — channel link, atom self-reference, cover image,
episode GUIDs and enclosures all derive from that single string. Do the
replacement *before* submitting the feeds anywhere: episode GUIDs should
never change after listeners have subscribed.

## Publishing on GitHub Pages, step by step

1. On github.com (account `ajmcastro`), create a new **public** repository
   named exactly **`podcasts`**.
2. Upload or push the contents of this folder into it, keeping the structure:
   `conscious-machines/` and `agents-unresolved/` at the repository root
   (this README can go in too; it does no harm).
   - Web upload: "Add file → Upload files", drag the two folders in, commit.
   - Or with git: clone the empty repo, copy the two folders in,
     `git add . && git commit -m "Podcast feeds" && git push`.
3. In the repo, go to **Settings → Pages**. Under "Build and deployment",
   set Source to **Deploy from a branch**, branch **`main`**, folder
   **`/ (root)`**, and save.
4. Wait a minute or two for the first deploy. The feeds are then live at the
   two URLs above. Open each feed URL in a browser to confirm it loads
   (you should see raw XML), and open one episode MP3 URL to confirm the
   audio downloads/plays.
5. Optional but recommended: run each feed URL through a free validator
   (e.g. podba.se/validate or the Cast Feed Validator) before submitting.

Note: GitHub Pages serves files up to 100 MB per file and ~1 GB total for
the site — the current episodes are ~15 MB each, so there is room for many
episodes, but it is worth remembering as the archive grows.

## Follow-up: getting listed

### Apple Podcasts Connect (podcastsconnect.apple.com)
Draft shows for both podcasts already exist there from the first attempt
(Conscious Machines show ID 6850897563; Agents, Unresolved show ID
6850897896), created from the old Muse feeds. Two ways forward:

- **Preferred:** delete each draft and add the show again with the new
  self-hosted feed URL. The drafts were never published, so nothing is lost.
- Or open the draft and, if Connect offers a way to change the RSS feed URL,
  replace it with the new one.

Then fill in anything Connect asks for, set Artist to "Antonio de Castro"
(it is read from the feed), confirm the category (Science for Conscious
Machines, Technology for Agents, Unresolved — also read from the feed), and
submit for review. Approval typically takes from a few hours to a few days.

### Spotify for Creators (creators.spotify.com)
Choose "Add your podcast" → "Find an existing show" → "Somewhere else" and
paste the new feed URL. The Author and Email fields Spotify rejected before
are now present in the feed, so validation should pass. Spotify will send an
ownership-verification code to the email address in the feed
(frisky.antonio@gmail.com) — enter it to claim the show, then set the
category (Science / Technology) and country if asked, and submit.

### Everywhere else
Most other directories (Overcast, Pocket Casts, Amazon Music, etc.) pick up
shows from Apple's index automatically once the Apple listing is live. No
separate submissions are normally needed.

## Adding future episodes

Each new episode, for either show:

1. Copy the episode MP3 into that show's `episodes/` folder, keeping its
   original filename.
2. In that show's `feed.xml`, add a new `<item>` **at the top of the item
   list** (items are newest-first), following the existing items as a
   template: title, description, pubDate (RFC 822), guid = the episode's
   URL, enclosure with the MP3's exact byte size as `length` and
   `type="audio/mpeg"`, `itunes:duration` as MM:SS, `itunes:episode` with
   the next episode number, `itunes:episodeType` full.
3. Update the channel `<lastBuildDate>` to the new episode's date.
4. Commit and push. GitHub Pages redeploys automatically within a minute
   or two; Apple and Spotify pick up the new episode from the feed on
   their own schedule (usually within hours).

Tony prepares the updated `feed.xml` and the episode file for each new
episode as part of the weekly production runs, ready to push.
