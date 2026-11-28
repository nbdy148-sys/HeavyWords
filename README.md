# ⚖️ Heavy Words

A typing physics game. Words you type fall onto a beam balanced on a single point. Consonants are weights, vowels are balloons, and you have to keep the beam from tipping over.

**Play:** https://nbdy148-sys.github.io/heavywords/

## How to play

1. Press **Enter** (or the Start button) to begin.
2. Aim with **← →** or the mouse / touch.
3. Type a word and press **Enter** to drop it.
4. Keep the beam level. Red "gremlin" words fall on their own, so counter them quickly.

## The physics

| Letter | Effect |
| ------ | ------ |
| Common consonants (T, N, S, R…) | Weight 1, pushes down |
| Rare letters (J, Q, X, Z, K, V, W) | Weight 2, pushes down hard |
| Vowels (A, E, I, O, U) | Balloon, lifts by 0.6 |

- Longer words weigh more.
- The farther a word lands from the centre, the more torque it applies.
- A vowel-only word like `AUDIO` is pure lift, so you can use it to raise one side.
- Past about 15° of tilt, words slide downhill. If 3 of your words fall off, you lose.
- If the beam tips past about 37°, it collapses.

## Scoring

- Points for every letter you place: 10 for a consonant, 20 for a rare letter, 6 for a vowel.
- +5 per second while the beam is held level.
- Your best score is saved in your browser.

## Features

- Real-time lever physics with damping, impact kicks and sliding
- Live preview of each word's net weight and drop position
- Gremlin words that arrive faster and heavier as the game goes on
- Works with keyboard, mouse and touch
- One file, no libraries, no network needed

## Run it yourself

Open `index.html` in any modern browser, or host it on any static host (GitHub Pages, Netlify, Cloudflare Pages, itch.io).

## Tuning

The balance constants are at the top of the script: `K` (stiffness), `ZETA` (damping), `LIM` (collapse angle), `SLIDE0` (slide threshold), and the `GREMLINS` word lists. Change them to make the game easier or harder.
