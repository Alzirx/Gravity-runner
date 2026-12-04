# Gravity Runner — Testing and Results

## Scope and honest test status
The source code was reviewed on December 4, 2026. This review confirms that the expected handlers, conditions, and screen text exist in `index.html`. It does **not** count as a live browser test. No browser interaction or real gameplay session was executed during this review, so gameplay tests below remain **NOT RUN** until someone tests them in a browser.

## Test environment
- Game file: `index.html`
- Source review date: December 4, 2026
- Browser and version: Not recorded — live test not yet performed
- Tester: Fill in after running the tests

## Test results

| # | Test | Expected result | Code review / actual result | Live test status |
|---|---|---|---|---|
| 1 | Hold Space during a round | One gravity flip on initial keydown; browser repeat events do not trigger more flips | **Code check:** `event.repeat` is checked and repeated keydown events return before calling `flipGravity()`. Live behavior not observed. | NOT RUN |
| 2 | Release and press Space again | A new key press flips gravity once again | **Code check:** a fresh non-repeat keydown reaches `flipGravity()` while the round is running. Live behavior not observed. | NOT RUN |
| 3 | Hold Space after Game Over | The finished round does not restart from Space | **Code check:** after the first round, `hasStarted` is true and `running` is false; the key handler calls `flipGravity()`, which returns when not running. Live behavior not observed. | NOT RUN |
| 4 | Game Over screen | A collision stops the round and displays GAME OVER with PLAY AGAIN | **Code check:** collision calls `endGame()`, which stops the round and displays the overlay. Live behavior not observed. | NOT RUN |
| 5 | Reach 20 points | The round stops and displays YOU WIN! | **Code check:** `WIN_SCORE` is 20; reaching the target calls `winGame()`, which stops the round and displays YOU WIN!. Live behavior not observed. | NOT RUN |
| 6 | Play Again button | Clicking the button resets the score and starts a fresh round | **Code check:** the button click handler calls `startGame()`, which resets round state and starts the animation loop. Live behavior not observed. | NOT RUN |
| 7 | Tap/click game canvas | A pointer press flips gravity during an active round | **Code check:** the canvas has a `pointerdown` handler that calls `flipGravity()` only while running. Live behavior not observed. | NOT RUN |
| 8 | Responsive layout | Header and score area adapt on narrow screens | **Code check:** a CSS media query at 560px stacks the header and adjusts score spacing. Visual rendering not checked. | NOT RUN |

## Manual test instructions
1. Open the game in a desktop browser.
2. Start a round. Hold Space briefly and watch the gravity direction; it should change once, not repeatedly.
3. Release Space and press it again; the direction should change once more.
4. Let the player hit an obstacle. Confirm GAME OVER appears. Hold Space and confirm the round does not restart.
5. Click PLAY AGAIN and confirm the score resets and the round starts.
6. Play until the score reaches 20. Confirm YOU WIN! appears and the round stops.
7. If possible, repeat the basic layout check at a narrow/mobile browser width.

## Evidence log
Do not change a test to PASS until you have personally run it and observed the result. Record the actual browser, date, and result below.

| Test # | Actual observed result | Pass / Fail | Screenshot filename |
|---|---|---|---|
| 1 | Not run yet | Not tested | — |
| 2 | Not run yet | Not tested | — |
| 3 | Not run yet | Not tested | — |
| 4 | Not run yet | Not tested | — |
| 5 | Not run yet | Not tested | — |
| 6 | Not run yet | Not tested | — |
| 7 | Not run yet | Not tested | — |
| 8 | Not run yet | Not tested | — |

## Code-level notes
- The held-key guard is present: repeated Space keydown events are ignored using `event.repeat`.
- The initial Space press starts the game only before the first round; after a round has ended, Space does not call the start function.
- The Play Again button is the explicit restart control.
- The victory condition and victory overlay are both present in the source.
- Best score is stored in browser `localStorage`; this behavior has not been tested across browser sessions.

## Limitations
This report is a source-code review plus a manual test plan, not proof of successful gameplay. Browser-only behavior, collision timing, the visual overlays, keyboard auto-repeat, and localStorage still need live testing. Add genuine screenshots to the `screenshots/` folder after performing the tests. Never use mock or generated screenshots as test evidence.
