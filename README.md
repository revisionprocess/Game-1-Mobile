# Game 1 - Mobile

**MushMash** for iPhone: a four-player mushroom snake battle, played in the browser. Free, with no accounts, APIs or installs.

This is its own build in its own repository. It was forked from **desktop v19** of [Game 1](https://github.com/revisionprocess/Game-1), and the two are developed separately.

- **Play:** https://revisionprocess.github.io/Game-1-Mobile/ (always opens the newest version)
- **Each version, kept permanently:** `https://revisionprocess.github.io/Game-1-Mobile/vN/`

| Path | What it is |
|---|---|
| `src/mushmash-mobile.js` | Source of the game. Edit this one. |
| `build.mjs` | `node build.mjs` builds `docs/vN/`. No dependencies. |
| `versions.json` | Version history. Add an entry, then build, to make a new `docs/vN/`. |
| `assets/` | Artwork and audio. |
| `tests/run-mobile-tests.mjs` | `node tests/run-mobile-tests.mjs`: iPhone-emulated tests with real touch input (needs Playwright). |
| `icons/`, `tools/make-icons.mjs` | Home-screen icons, made from the Red character art. |
| `docs/` | The published site. Built, so don't edit it by hand. |
| `index.html` | Sends visitors to `docs/`, so the main link works if Pages serves the repository root. |

## Publishing

Settings → Pages → Deploy from a branch → `main`, `/docs`. Every push to `main` then updates the live site.

## What's the same
Everything that makes up the game is unchanged: the rules, AI, power-ups A–D and the inventory, phases and spore goals, scoring, difficulty curve, Boredom, the Red Castle and its waves, hearts, art, music, sound effects and sayings. Speeds are the same in cells per second.

## What's different (phone only)
- **Portrait arena: 25 × 45 cells instead of 41 × 27.** That's about the same area (1,125 vs 1,107 cells), so spore density, Boredom coverage and pacing hold. Left and right still wrap, and the top and bottom walls still have the purple gates. Each player starts in the same corner as on desktop, now facing along the long side.
- **Full screen.** The canvas covers the whole screen at Retina resolution. The arena fits between the HUD and the home indicator and is never stretched, and the soil runs behind the HUD and around the edges. The layout respects the Dynamic Island or notch, rounded corners and the home indicator. Scrolling, zoom, text selection and rubber-banding are blocked.
- **Swipe to steer, anywhere.** Up, down, left and right. The snake keeps going until the next swipe, and reversing is allowed. A swipe counts after 18 px of travel along one axis, so taps and wobbly diagonals don't turn you. One continuous drag can chain turns. Swipes that start on a button don't steer.
- **One ACTION button** (bottom right) replaces Space:
  - Grey and see-through when there's nothing to use. Swipes pass through it.
  - Gold, showing the letter, when a power-up is ready.
  - Green with a timer ring while C (tap to fire) or D (hold to boost) runs.
  - Shows A's timer while invincible.
  - Stored power-ups sit above it as small chips. Tap a chip to make it the next one used. The rest keep their pickup order.
- **Top HUD:** phase (with the wave in Phase 10), your big hearts, spores this phase as `24 / 45` (`/ 150+` in Phase 10), **VS** and **❚❚**.
- **VS** opens a small drawer with each rival's lives as colored dots, plus music and sound toggles. It's closed by default, tap again to close it, and it doesn't pause the game.
- **Touch versions of every key:**

| Desktop | Phone |
|---|---|
| Enter on the loading screen | Tap |
| 1–4, then Enter | Tap a color, then TAP TO BEGIN |
| Enter to advance | Tap the bouncing PHASE COMPLETE banner |
| Z / P / Esc | ❚❚ in the HUD, then RESUME or MAIN MENU |
| Space | The ACTION button |
| Game Over | RESTART, CHOOSE COLOR and WATCH buttons |

  The hidden shortcuts work by swiping on the color screen after picking a color: ↓ ↓ ↓ for A·B·C·D, and ↑ ↓ ← → for the Red Castle. A keyboard still works but is never needed.
- **Phone behavior:**
  - Pauses when the app goes to the background or the phone is turned sideways. A sideways phone shows a "turn your phone upright" card.
  - Audio unlocks on the first tap, as iOS requires, and re-unlocks after interruptions.
  - Audio settings are stored separately from desktop.
- **Add to Home Screen:** in Safari, use Share → Add to Home Screen. The game then opens full screen with no browser bars, portrait, with its own icon.

## Still to check on a real iPhone
The automated tests emulate iPhone SE, 14 and 15 Pro Max (with simulated notch insets) in Chromium. Still to check by hand in Safari: how swipes feel, audio after locking and unlocking the phone, and the home-screen launch.
