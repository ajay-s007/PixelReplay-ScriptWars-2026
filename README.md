### PixelReplay — Script Wars 2026 Task 02

A responsive 16×16 pixel-art editor built with pure HTML, CSS and Vanilla JavaScript. Uses DOM grid cells (not Canvas) and event delegation.

### Live Demo

https://pixelreplay-scriptwars-2026.netlify.app

### Features

- 16×16 CSS Grid with 256 interactive cells.
- Click-and-drag painting using delegated Pointer Events.
- Color palette, custom color picker and eraser.
- Undo and Redo with one transaction per drag stroke.
- Ctrl/⌘ + Z and Ctrl/⌘ + Y keyboard shortcuts.
- Redo history clears when a new edit is made.
- Time-lapse replay with 1×, 2× and 4× speeds.
- Editing is locked during playback.
- localStorage persistence for board and history.
- Clear Board functionality.
- Responsive mobile-friendly layout.

### Run Locally

Open "index.html" in a modern browser. No installation or build step is required.

Data Structures and Implementation

Each completed drag stroke is stored as one object in "undoStack":

{
  changes: [
    { index: 17, before: "#ffffff", after: "#ef4444" },
    { index: 18, before: "#ffffff", after: "#ef4444" }
  ]
}

A "visited Set" ensures each cell is recorded only once per continuous stroke. If the pointer crosses the same cell again, its original color is preserved.

Replay uses a separate chronological "actionLog" containing cell index and color information.

### README Questions

Q1. When dragging across 5 cells, what data is pushed to undoStack? What if the same cell is crossed twice?

One stroke object is pushed, containing a "changes" array. Each entry stores "{ index, before, after }". The visited Set prevents duplicate entries, preserving the cell's original color on its first visit.

Q2. Does replay read undoStack? What happens when speed changes or Clear Board is pressed?

Replay reads from the separate chronological "actionLog", not directly from "undoStack". The speed selector controls playback speed. Clear Board stops active playback and clears the board and history after confirmation.

### Evidence

Add screenshots or a short screen recording showing:

- Painting with click-and-drag.
- Undo and Redo.
- Replay at different speeds.
- Refresh persistence.
- Clear Board.

![Screenshot 1](Screenshot_20261220_104515.jpg)

![Screenshot 2](Screenshot_20261220_104521.jpg)

![Screenshot 3](Screenshot_20261220_104527.jpg)

![Screenshot 4](Screenshot_20261220_104536.jpg)

### Technologies Used

- HTML5
- CSS3
- Vanilla JavaScript
- CSS Grid
- Pointer Events
- localStorage

### Deployment

Deployed using Netlify with GitHub integration. Updates to the main branch trigger automatic deployment.

Built for SCRIPT WARS 2026 — TASK 02: PIXEL REPLAY.
