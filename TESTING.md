# Gravity Runner — Testing and Results

## Scope and honest test status
The source code was reviewed on December 4, 2026. The two screenshots supplied on December 4, 2026 provide visual evidence of the initial screen and the victory screen at 20 points. The victory-screen test is marked **PASS** based on that screenshot. Other tests remain **NOT RUN** unless the supplied screenshots directly show them. A screenshot does not prove keyboard-repeat behavior, collision handling, or the Play Again button works.

## Test environment
- Game file: `index.html`
- Screenshot date: December 4, 2026
- Browser and version: Not recorded
- Tester: Not recorded

## Test results

| # | Test | Expected result | Code review / actual result | Live test status |
|---|---|---|---|---|
| 1 | Hold Space during a round | One gravity flip on initial keydown; browser repeat events do not trigger more flips | **Code check:** `event.repeat` is checked and repeated keydown events return before calling `flipGravity()`. No screenshot evidence for this test. | NOT RUN |
| 2 | Release and press Space again | A new key press flips gravity once again | **Code check:** a fresh non-repeat keydown reaches `flipGravity()` while the round is running. No screenshot evidence for this test. | NOT RUN |
| 3 | Hold Space after Game Over | The finished round does not restart from Space | **Code check:** after the first round, `hasStarted` is true and `running` is false; the key handler calls `flipGravity()`, which returns when not running. No screenshot evidence for this test. | NOT RUN |
| 4 | Game Over screen | A collision stops the round and displays GAME OVER with PLAY AGAIN | **Code check:** collision calls `endGame()`, which stops the round and displays the overlay. No screenshot evidence for this test. | NOT RUN |
| 5 | Reach 20 points | The round stops and displays YOU WIN! | **Observed:** supplied screenshot shows SCORE: 20, BEST: 20, and the YOU WIN! overlay. | **PASS — screenshot evidence** |
| 6 | Play Again button | Clicking the button resets the score and starts a fresh round | **Code check:** the button click handler calls `startGame()`, which resets round state and starts the animation loop. The screenshot shows the button, but does not show it being clicked. | NOT RUN |
| 7 | Tap/click game canvas | A pointer press flips gravity during an active round | **Code check:** the canvas has a `pointerdown` handler that calls `flipGravity()` only while running. No screenshot evidence for this test. | NOT RUN |
| 8 | Responsive layout | Header and score area adapt on narrow screens | **Code check:** a CSS media query at 560px stacks the header and adjusts score spacing. Visual rendering at mobile width not checked. | NOT RUN |

## Manual test instructions
1. Open the game in a desktop browser.
2. Start a round. Hold Space briefly and watch the gravity direction; it should change once, not repeatedly.
3. Release Space and press it again; the direction should change once more.
4. Let the player hit an obstacle. Confirm GAME OVER appears. Hold Space and confirm the round does not restart.
5. Click PLAY AGAIN and confirm the score resets and the round starts.
6. Play until the score reaches 20. Confirm YOU WIN! appears and the round stops.
7. If possible, repeat the basic layout check at a narrow/mobile browser width.

## Evidence log
The screenshots were supplied in this conversation. Add the actual image files to this folder in GitHub so the evidence is stored with the project. Do not mark a test PASS unless the screenshot or direct observation supports it.

| Test # | Actual observed result | Pass / Fail | Screenshot filename |
|---|---|---|---|
| Initial screen | Gravity Runner title, instructions, and START GAME button are visible. | Evidence captured | `01-start-screen.webp` |
| 5 | SCORE: 20 and BEST: 20 are visible with the YOU WIN! overlay. | PASS | `02-you-win.webp` |
| 1 | Not run yet | Not tested | — |
| 2 | Not run yet | Not tested | — |
| 3 | Not run yet | Not tested | — |
| 4 | Not run yet | Not tested | — |
| 6 | Not run yet; button is visible but was not shown being clicked. | Not tested | — |
| 7 | Not run yet | Not tested | — |
| 8 | Not run yet | Not tested | — |

## Code-level notes
- The held-key guard is present: repeated Space keydown events are ignored using `event.repeat`.
- The initial Space press starts the game only before the first round; after a round has ended, Space does not call the start function.
- The Play Again button is the explicit restart control.
- The victory condition and victory overlay are both present in the source.
- Best score is stored in browser `localStorage`; this behavior has not been tested across browser sessions.

## Limitations
This report combines a source-code review with limited screenshot evidence. Only the victory screen at 20 points is confirmed by the supplied gameplay screenshot. The initial screen is also documented visually. Browser-only behavior, collision timing, keyboard auto-repeat, Play Again interaction, pointer controls, and responsive rendering still need live testing. The screenshots are not yet committed to this repository; add the two image files to `screenshots/` in GitHub.
