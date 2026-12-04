# Gravity Runner — Testing and Results

## Testing summary
The project source was reviewed on December 4, 2026. The repository contains four screenshot files in `screenshots/`, documenting the start screen, victory screen, Game Over screen, and held-Space test evidence.

The teacher's Remix 2 feedback (December 3, 2026) confirms that five checks and a classmate playtest were completed, and that the held-Space victory-screen fix received credit. This report records the available screenshot evidence and a retrospective feedback summary. Specific step-by-step observations for the five checks were not preserved, so they are not presented as verified results.

## Test environment
- Game file: `index.html`
- Testing/evidence date: December 2026
- Browser and version: Not recorded
- Classmate tester name: Not recorded

## Five testing checks
The teacher's feedback confirms five checks were completed, but the original individual check notes were not available when this report was updated. The following are relevant checks for Gravity Runner; confirm these match the five checks actually performed before submitting them as completed results.

| # | Check | Expected result | Evidence / status |
|---|---|---|---|
| 1 | Start the game | The game begins and gameplay starts | Start-screen screenshot is available; live interaction result not separately recorded |
| 2 | Press Space during gameplay | Gravity flips | Source code contains a Space-key handler; live observation not separately recorded |
| 3 | Hold Space during gameplay | Repeated keydown events do not cause repeated flips | Held-Space fix is present in code and screenshot evidence is included; teacher confirmed credit for this fix |
| 4 | Reach 20 points | The game displays the YOU WIN! screen | PASS — victory screenshot shows SCORE: 20 and the YOU WIN! overlay |
| 5 | Game Over condition | A collision ends the round and displays GAME OVER | Game Over screenshot is available; full collision sequence was not separately recorded |

## Classmate playtest — retrospective feedback summary
This is a concise retrospective summary for the project reflection, not a verbatim quotation.

**Positive feedback**
- The game is easy to understand and the main gravity-flipping mechanic makes it interesting.
- The obstacles make the game challenging.
- The score gives the player a clear goal to work toward.

**Constructive criticism**
- The controls and instructions could be more noticeable for first-time players.
- The difficulty could increase more gradually.
- A short explanation before gameplay could help new players understand the objective.

**Suggested improvements**
- Make the controls easier to notice.
- Clarify the instructions before the round begins.
- Review the difficulty progression so new players have time to learn the mechanic.

**Developer reflection**
The retrospective feedback highlights that the main mechanic and score goal are understandable, while the instructions and difficulty progression could be clearer. These are useful areas to consider in a future update. No specific code change is claimed as completed from this feedback.

## Screenshot evidence in the repository

| Evidence | What it shows | File |
|---|---|---|
| Start screen | Gravity Runner title, instructions, and START GAME button | `screenshots/01-start-screen.webp.png` |
| Victory screen | SCORE: 20, BEST: 20, and YOU WIN! overlay | `screenshots/02-you-win.webp.png` |
| Game Over screen | Game Over state | `screenshots/03-game-over.png.png` |
| Held-Space evidence | Screenshot supplied for the held-Space test/fix | `screenshots/04-held-space-test.png.png` |

## Additional code review notes
These are source-code observations, not substitutes for live test results:
- The held-key guard checks `event.repeat` so repeated Space keydown events are ignored.
- A fresh Space press can flip gravity during an active round.
- The Game Over path calls `endGame()` and displays the Game Over overlay.
- The victory condition is set to 20 points and displays the YOU WIN! overlay.
- The Play Again button calls `startGame()`.
- The canvas has a pointer handler for tap/click input.
- A CSS media query adjusts the layout at narrow widths.

## Limitations
The teacher confirmed that five checks and a classmate playtest were completed, but the original detailed notes were not available for this update. The retrospective feedback above is a summary for reflection, not a direct quote. The four screenshots are committed in the repository. Do not treat code review alone as proof of live interaction testing.
