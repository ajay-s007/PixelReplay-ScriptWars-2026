# PixelReplay — Script Wars 2026 Task 02

A responsive 16×16 pixel-art editor built with **pure HTML, CSS and Vanilla JavaScript**. It uses DOM grid cells (not Canvas) and event delegation.

## Features
- 16×16 CSS Grid with delegated Pointer Events for click-and-drag painting.
- Color palette, custom color input and eraser.
- One Undo/Redo transaction per drag stroke; Ctrl/⌘+Z and Ctrl/⌘+Y.
- Redo branch clears when a new stroke is recorded.
- Time-lapse replay with 1×, 2× and 4× speeds; editing is locked during playback.
- localStorage persistence for board, undo/redo stacks and action log.
- Clear Board and responsive mobile layout.

## Run locally
Open `index.html` in a modern browser. No installation or build step is required.

## Data structures and implementation notes
Each completed stroke is stored in `undoStack` as:
```js
{
  changes: [
    { index: 17, before: "#ffffff", after: "#ef4444" },
    { index: 18, before: "#ffffff", after: "#ef4444" }
  ]
}
```
The `visited` Set ensures a cell is recorded only once per continuous pointer stroke. If the pointer passes over the same cell again, its first `before` color is retained.

Replay reads from a separate chronological `actionLog`, not from `undoStack`. Changing speed updates the replay interval; Clear Board stops active playback and clears the board and history. The replay is locked against user edits.

## README questions
### Q1. When I drag across 5 cells, what exact data is pushed to undoStack? What if the same cell is crossed twice?
One stroke object is pushed, containing a `changes` array with one entry per changed cell. Each entry stores `{ index, before, after }`. A `visited` Set is checked before recording a cell. The cell's original color is captured only on its first visit in that stroke, so crossing it again cannot overwrite the original color.

### Q2. Does replay read undoStack? What happens when speed changes or Clear Board is pressed?
Replay reads the separate `actionLog`, which stores `{ index, color }` entries in chronological order. The speed selector changes the delay used between replayed actions. Clear Board stops playback, asks for confirmation, then clears the board, undo/redo history and action log.

## Evidence
Add your own screenshots or a short screen recording showing:
1. Painting with click-and-drag.
2. Undo and Redo.
3. Replay at different speeds.
4. Refresh persistence and Clear Board.

## Deployment
Deploy this folder using Netlify Drop, Netlify connected to GitHub, or GitHub Pages.
