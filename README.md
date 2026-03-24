# Tetris Game

A classic Tetris game built with HTML, CSS, and JavaScript.

## Features

- Classic Tetris gameplay with 7 standard tetromino shapes
- Ghost piece showing where the current piece will land
- Next piece preview
- Score, level, and lines cleared tracking
- High score persistence using localStorage
- 7-bag randomizer for fair piece distribution
- Wall kick system for smooth rotation
- Pause functionality
- Exit button to return to menu
- Responsive side panel with game stats

## Controls

| Key | Action |
|-----|--------|
| ← → | Move left/right |
| ↑ | Rotate clockwise |
| ↓ | Soft drop |
| Space | Hard drop |
| Z | Rotate counter-clockwise |
| P | Pause/Resume |

## How to Play

1. Open `index.html` in a web browser
2. Click **PLAY NOW** to start the game
3. Use arrow keys to move and rotate pieces
4. Complete lines to score points and level up
5. Game speed increases with each level

## Files

- `index.html` - Main menu/dashboard
- `tetris.html` - The Tetris game

## Scoring

| Lines Cleared | Points |
|---------------|--------|
| 1 | 100 × level |
| 2 | 300 × level |
| 3 | 500 × level |
| 4 | 800 × level |

Hard drops award 2 bonus points per row dropped.
Soft drops award 1 point per row dropped.

## Technical Details

- Pure HTML/CSS/JavaScript (no frameworks)
- Canvas-based rendering
- requestAnimationFrame for smooth game loop
- localStorage for high score persistence
- SRS (Super Rotation System) compatible wall kicks

Enjoy the game!
