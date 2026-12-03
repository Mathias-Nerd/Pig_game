# Pig_game — Two-Player Turn-Based Dice Game

An interactive two-player browser dice game built with **HTML5**, **CSS3**, and **Vanilla JavaScript (ES6+)** featuring turn-switching mechanics, cumulative round scoring, dynamic dice rendering (`dice-1.png`–`dice-6.png`), and win-state locking[span_2](start_span)[span_2](end_span).

## Logic & Flowchart
![Pig Game Flowchart](./pig-game-flowchart.png)[span_3](start_span)[span_3](end_span)

## Overview & Gameplay Rules
- Two players compete to reach the target winning score (**100 points**) first.
- Clicking **Roll Dice** generates a random roll (`1`–`6`) and updates the active dice image (`dice-1.png` through `dice-6.png`)[span_4](start_span)[span_4](end_span):
  - Rolling `2`–`6` adds the roll to the active player's **Current** score.
  - Rolling `1` resets the active player's **Current** score to `0` and switches the active turn to the opponent.
- Clicking **Hold** adds the **Current** score to the active player's total score, checks for a win condition, and either locks the game state in a win or passes the turn.
- Clicking **New Game** resets scores, active player state, dice visibility, and win styling for a fresh match.

## Project Architecture
- `index.html`: Structures the two-player score panels, total and current score readouts, dice image element, and **New Game**, **Roll Dice**, and **Hold** buttons[span_5](start_span)[span_5](end_span).
- `style.css`: Styles the split layout, active player highlight, winning state, and button controls[span_6](start_span)[span_6](end_span).
- `script.js`: Handles application state (`scores`, `currentScore`, `activePlayer`, and `playing`), DOM updates, dice image swapping, turn switching, and win-state locking[span_7](start_span)[span_7](end_span).
- `dice-1.png` – `dice-6.png`: Dice face image assets rendered dynamically during gameplay[span_8](start_span)[span_8](end_span).
- `pig-game-flowchart.png`: Visual flow diagram of game rules, turn transitions, and state updates[span_9](start_span)[span_9](end_span).
- `.prettierrc`: Code formatting configuration for consistent styling across project files[span_10](start_span)[span_10](end_span).

## Accessibility Considerations
- **Semantic Interactive Controls:** Uses `<button>` elements for **New Game**, **Roll Dice**, and **Hold** so actions are reachable via keyboard (`Tab`) and activated with `Enter` or `Space`.
- **Descriptive Image Alt Text:** Provides meaningful `alt` attributes on the dice graphic so assistive technologies convey what is displayed.
- **Multi-Cue State Feedback:** Combines active-player styling and winner cues with visible score updates rather than relying on colour alone.
- **Readable Layout & Contrast:** Keeps total scores, current round scores, and action buttons clearly separated and legible.

## Setup Steps
1. Clone the repository:
   ```bash
   git clone [https://github.com/Mathias-Nerd/Pig_game.git](https://github.com/Mathias-Nerd/Pig_game.git)
   
2. Navigate into the project directory
   cd Pig_game
3. Open index.html in your browser, or run it through a local server such as Live Server in VS Code.
   
---

### **2. Quick Wins You Can Do Right on That Page**
* **Edit `README.md` directly on GitHub:** Tap the **pencil icon** on the `README` card right below the file list in your screenshot to paste the updated README immediately without needing to pull/push first[span_11](start_span)[span_11](end_span).
* **Turn on GitHub Pages:** Tap **Settings** in the top repo bar (visible in your screenshot) → **Pages** → set **Source** to **Deploy from a branch**, pick `main` and `/ (root)`, and save[span_12](start_span)[span_12](end_span). That gives you a live URL (`[https://mathias-nerd.github.io/Pig_game/](https://mathias-nerd.github.io/Pig_game/)`) to put in your LinkedIn **Featured** and **Projects** sections.
* **Add GitHub Topics:** Tap the **gear icon** next to **About** on the right panel to add tags like `javascript`, `html5`, `css3`, `dom-manipulation`, and `game` so your repo is easier to discover[span_13](start_span)[span_13](end_span).

Would you like to move on to the `README.md` for your next repository (`Guess My Number`, `Modal Window`, `Move It`, or `D.ACE CONCEPT`) next?
