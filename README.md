# keychain

A page for an NFC tag: tap the tag, the song starts and the letter types itself out.

## What goes in this folder

| File | What it is |
|---|---|
| `index.html` | the whole page — nothing else is needed to make it work |
| `song.mp3` | your song (add it yourself) |
| `cover.jpg` | optional picture above the letter — leave it out and a soft gradient shows instead |

## 1. Add your song

Drop the audio file into this folder and name it `song.mp3`.
Keep it under ~8 MB so it starts quickly on mobile data. `.m4a` and `.ogg` also work —
just change `audioSrc` in the config to match the filename.

## 2. Write your letter

Open `index.html` and edit the `CONFIG` block near the top. It's the only part to touch:

```js
const CONFIG = {
  songTitle : "Song title",
  artist    : "Artist name",
  audioSrc  : "song.mp3",
  coverSrc  : "cover.jpg",
  typingSpeed: 55,     // ms per character — higher is slower
  loopSong  : true,
  letter: `your words go here,
  line breaks are kept exactly as you type them`
};
```

The letter sits between backticks, so write it as naturally as you like — blank lines
and all. Avoid using a backtick character inside the letter itself.

## 3. Put it online

Push this folder to GitHub, then **Settings → Pages → Source: Deploy from a branch →
main / (root) → Save.** A minute later the page is live at:

```
https://samira-jpg.github.io/keychain/
```

## 4. Write the link to the tag

Install **NFC Tools** (Android or iOS) → Write → Add a record → URL → paste the link
above → Write, then hold the tag to the back of the phone.

Test the link in a browser before you lock the tag. "Lock tag" in NFC Tools is
permanent and can't be undone.

## Notes

- **The first tap.** Phone browsers refuse to play sound until someone touches the
  screen, so the page opens on a "tap anywhere to open" cover. That tap starts the
  song and the typing together.
- **Timing.** At `typingSpeed: 55` the letter runs at roughly 15 characters a second,
  with longer pauses at full stops and line breaks. Raise the number to slow it down.
- **Phone-first.** Designed for a phone screen; it still looks fine on a laptop.
