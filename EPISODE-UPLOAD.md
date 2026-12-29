# Adding a new episode — upload instructions

The public listings (Apple Podcasts and Spotify) read the self-hosted feeds in
this repo, so every new episode needs two things: the MP3 in the repo, and a
new item in the show's `feed.xml`.

## Your part — upload the MP3

1. Tony delivers each new episode in the chat and reminds you of this file,
   with the exact filename for that episode.
2. Put the episode file here, keeping the exact filename Tony gives you:
   - Conscious Machines → `conscious-machines/episodes/<filename>.mp3`
   - Agents, Unresolved → `agents-unresolved/episodes/<filename>.mp3`
   - Torque & Power → `torque-power/episodes/<filename>.mp3`
   - Enceladus Mission Control → `enceladus-mission-control/episodes/<filename>.mp3`
3. Either way works:
   - **Web UI:** open the folder above → **Add file → Upload files** → drop the
     MP3 → **Commit changes**.
   - **Local git:** clone or pull this repo, copy the MP3 into the folder,
     commit and push.
4. Tell Tony "uploaded" in the chat.

Do not rename the file — the feed entry points at that exact name.

## Tony's part — the feed

Once the MP3 is in, Tony adds the episode as the newest item in the show's
`feed.xml` (title, description, date, duration, enclosure URL under
`https://ajmcastro.github.io/podcasts/…`) and pushes the updated feed.
Apple Podcasts and Spotify then pick the episode up from the feed on their own
— usually within a day, no further submission needed.
