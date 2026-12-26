# Aim Trainer

A simple aim training game built with Python and Pygame. Targets appear at random positions, grow, then shrink. Click them before they disappear.

## Features

- A new target every 0.7 seconds
- Targets that grow to a 30 px radius and then shrink away
- Live display of time, speed (targets per second), hits and remaining lives
- End screen with time, speed, hits and accuracy

## Requirements

- Python 3.6 or later
- Pygame

## Installation

```bash
pip install pygame
```

## Running the game

Save the code as `main.py` (or use your own filename), then run:

```bash
python main.py
```

## How to play

1. Click each target before it shrinks to nothing.
2. Every target that disappears costs one life.
3. The game ends when you lose all 5 lives.
4. On the end screen, press any key or close the window to quit.

## Configuration

Change these values in the code to adjust the difficulty and appearance.

| Setting | Default | Description |
|---|---|---|
| `WIDTH`, `HEIGHT` | `700`, `500` | Window size in pixels |
| `TARGET_INCREMENT` | `700` | Milliseconds between new targets |
| `TARGET_PADDING` | `30` | Minimum distance of a target's center from the window edges |
| `LIVES` | `5` | Missed targets allowed before the game ends |
| `BG_COLOR` | `(0, 25, 45)` | Background color (RGB) |
| `Target.MAX_SIZE` | `30` | Maximum target radius |
| `Target.GROWTH_RATE` | `0.2` | Radius change per frame |
| `Target.COLOR`, `Target.SECOND_COLOR` | `'red'`, `'white'` | Colors of the target rings |

## Code overview

| Part | Purpose |
|---|---|
| `Target` | Handles a target's size, drawing and click detection |
| `draw` | Draws the background and targets |
| `draw_top_bar` | Draws the stats bar |
| `end_screen` | Shows final results and waits for the player to quit |
| `format_time` | Formats seconds as `MM:SS.t` |
| `get_middle` | Returns the x position that centers a surface |
| `main` | Runs the game loop |

## Known issues

- The window's close button doesn't work during gameplay, because `main` compares `event` to `pygame.QUIT` instead of `event.type`.
- The game crashes with `ZeroDivisionError` if it ends before you have clicked at all.