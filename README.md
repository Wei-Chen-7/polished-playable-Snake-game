# SNAKE

A single-file Snake game. No build step, no dependencies.

**To play:** download `snake.html` and open it in a browser.

## Controls

| Input | Action |
| --- | --- |
| Arrow keys / WASD | Steer |
| Space | Pause / resume; on the menu or game-over screen, start the current mode |
| Enter | Start the current mode from the menu or game-over screen |
| 1 / 2 / 3 | Start Chill / Classic / Gauntlet from the menu or game-over screen |
| R | Restart |
| Esc | Back to the menu |
| M | Sound on / off |
| Swipe on the board | Steer (touch) |
| Tap the board | Pause; tap again to resume (touch) |

The game pauses by itself when the window loses focus.

## Modes

| Mode | Walls | Obstacles | Speed |
| --- | --- | --- | --- |
| Chill | Wrap around | None | Slowest, gentle ramp |
| Classic | Deadly | From 100 points | Medium |
| Gauntlet | Deadly | From 50 points | Fastest, steepest ramp; timed power-ups last 3.6 s instead of 6 s |

The snake speeds up every 50 points. Once obstacles start, one more appears for every
50 points, up to 25.

## Scoring

- Red food: 10 points. Golden food: 50 points, but it disappears after 5 seconds.
- Eat again within 3 seconds to raise the combo multiplier, up to ×5.
- The best score is shared by all modes and lasts until the page is closed or reloaded.

## Power-ups

One appears after every 8 to 14 food eaten and stays for 8 seconds.

- **Ghost**: pass through your own body and obstacles (not walls)
- **Slow**: the snake moves more slowly
- **Shrink**: removes up to 4 segments, never going below 3
- **Magnet**: pulls food within 3 cells toward the head
