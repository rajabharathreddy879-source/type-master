# Type Master — Fight Card

A single-file typing fighter with a hand-printed boxing-bill look. Type the word (or sentence) to throw a punch, build combos, counter wind-ups, and don't get knocked out.

**Play live:** https://type-master-blush.vercel.app

## Modes

- **Classic** — best of 3 rounds on a 60-second clock.
- **Endless** — survive waves against changing opponents: Sprinter, Tank, Feinter, Healer.
- **Boss** — long sentences against The Titan, who gets **ENRAGED** at half health.

## Fight mechanics

- **Combos & fast hands** — chain words for a damage multiplier; finishing a word quickly adds a 1.25× bonus.
- **Counters** — finish a word while the enemy winds up to cancel the punch and deal 1.5× damage.
- **SUPER** — fill the meter with words and counters, then hit `Enter` for a big hit.
- **RED LETTER words** — rare red-inked words worth 1.5× damage, extra meter and bonus score.
- **Corner Cuts** — after a Classic round win or Endless wave, pick one of two tickets for the next bell: Second Wind, Heavy Hands, Slick Feet or Iron Lungs.
- **Post-fight stamps** — earn up to three awards such as `TITAN DOWN`, `FLAWLESS`, `COUNTER ARTIST` and `COMBO CLUB`.
- **Career record** — wins, words typed and best WPM are saved locally in the browser.
- **Crowd** — a hand-printed audience behind the ropes reacts to hits, combos, supers and wins.
- **Mobile keyboard** — on phones, tablets and narrow windows, a built-in QWERTY panel appears under the word slip (with Space and a Super key), so no physical keyboard is needed.

## Controls

| Key / control | Action |
|---|---|
| Letters (and `Space` when needed) | Type the current word or sentence |
| `Enter` | Fire SUPER when charged / rematch on result screen |
| `Esc` | Pause / resume |
| `1` / `2` | Pick a Corner Cut |
| Ticket buttons | Home, mute, pause |
| On-screen keys (mobile) | Tap letters, `Space`, and `Super`; use the ticket buttons to pause/home |

## Run locally

Open `index.html` directly, or serve the folder:

```sh
npx serve .
```

## Project files

- `index.html` — the complete game (HTML, CSS, canvas art, JS; no dependencies or external assets).
- `demos/` — the two UI direction previews explored while designing the Fight Card look (`demo-a.html` chose Fight Card; `demo-b.html` shows the Chalk Talk alternative).

## Deploy

Deployed on Vercel as a static single-file site. Any static host works — just publish `index.html`.
