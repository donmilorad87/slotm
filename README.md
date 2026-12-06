# Slot Mašina (slotm)

A browser slot machine with five 3D-animated reels. The front end is vanilla JavaScript (ES6 classes and modules) and CSS 3D transforms; every spin is resolved server-side by a small PHP controller that rolls the reels, checks the paylines and returns the new credit balance. The UI text is in Serbian.

## Features

- Five reels built as CSS 3D carousels (`rotateX` / `translateZ`), each with a staggered 5-second spin animation
- Bets of 2, 3, 4 or 5 $ per line, starting from 1000 credits
- Two payout modes: 1x5 (middle line only) or 3x5 with up to 7 selectable paylines
- Optional joker (costs 5x the current bet) placed on a reel position
- Winning lines drawn on a `<canvas>` overlay, plus a win screen listing which lines paid
- Server-side spin results in `controller.php` (random reel values, payline matching, payout table, and a check that the joker price sent by the client is really 5x the bet)
- Chance of a bonus mini-game after a win
- Spin counter, countdown progress bar and a stop button
- Animated logo from a sprite sheet on a canvas

## Tech stack

- HTML5, CSS3 (3D transforms)
- Vanilla JavaScript ES modules with ES6 classes (`SlotWeels`, `DrawLines`, `LogoSprite`)
- `fetch` POST with JSON to a PHP endpoint
- PHP (no framework, no database)

## Getting started

The JavaScript imports use absolute paths starting with `/slotm/`, so the project must be served from a `slotm` folder under the web root.

```bash
# from the directory that CONTAINS the slotm folder
php -S localhost:8000
# open http://localhost:8000/slotm/
```

Any PHP-enabled web server (Apache, Nginx + PHP-FPM) works the same way, as long as the folder is reachable at `/slotm/`.

## Project structure

```
slotm/
├── index.html              # game UI (reels, bet/line/joker controls)
├── controller.php          # spin logic: reel values, paylines, payouts, credits
└── assets/
    ├── script/
    │   ├── script.js       # entry point
    │   └── classes/        # SlotWeels, DrawLines, LogoSprite, Bingo, fetch helper
    ├── style/style.css
    └── img/                # sprite sheet, icons
```

## License

PolyForm Noncommercial License 1.0.0. See [LICENSE](LICENSE).
