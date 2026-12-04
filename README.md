# Dana's Birthday — Falling Skulls 💀

A single-page browser game for Dana's birthday. Drag to move the catcher, grab
falling skulls, dodge the bombs, and climb a shared leaderboard. Endless: the
score keeps rising until you run out of lives, and reaching 25 skulls triggers
the birthday celebration. Dark/gothic theme (black + skulls), mobile-first.

## Play
Open `index.html` in any browser, or visit the GitHub Pages URL.

## Features
- Touch/drag controls (mouse + arrow keys also work on desktop)
- Falling **skulls** 💀 (+1), rare **candles** 🕯️ (+3), **bombs** 💣 (cost a life)
- 3 lives, difficulty ramps up over time
- 🎂 Birthday celebration milestone at 25 skulls (play continues)
- **Shared leaderboard** via JSONBin — friends submit a name + score
- Personal best + localStorage fallback when the shared board is unreachable
- Sound effects with a mute toggle; haptics on mobile
- Zero dependencies — one self-contained HTML file

## Shared leaderboard setup (JSONBin)
Same approach as the Ken flappy game. In `index.html`, the `LB` config holds the
JSONBin access key (reused from Ken's game) and a `binId`:

```js
const LB = { key: "…", binId: "" };   // empty binId = per-device scores only
```

To make the board shared across everyone:
1. Create a new JSONBin bin whose contents are an empty array `[]`.
2. Paste its bin id into `LB.binId`.
3. Commit + push. The board goes live automatically (falls back to this-device
   scores if the bin is ever unreachable).

## Hosting (GitHub Pages)
Push to a public repo, then enable Pages (Settings → Pages → Deploy from branch →
`main` / root). The site serves at `https://<owner>.github.io/<repo>/`.
