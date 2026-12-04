# Gravity Runner — Testing and Remix Evidence

## Project summary
The held-Space victory-screen fix is present in the game code. The teacher's Remix 2 feedback credited this fix. The Remix 3 feedback also confirms the fix was visible, but says the peer-discovery evidence and in-class demo/explanation could not be verified.

This report distinguishes source-code observations, screenshot evidence, and the simulated peer-feedback example requested for the retrospective assignment.

## Test environment
- Game file: `index.html`
- Evidence date: December 2026
- Browser and version: Not recorded

## Five testing checks
The earlier teacher feedback said five checks were not documented. The original individual notes are not available here, so these are listed as relevant checks—not as five verified live-test results.

| # | Check | Expected result | Evidence currently available |
|---|---|---|---|
| 1 | Start the game | The game begins | Start-screen screenshot; live interaction result not separately recorded |
| 2 | Press Space during gameplay | Gravity flips | Source code contains a Space-key handler; live observation not separately recorded |
| 3 | Hold Space during gameplay | Repeated keydown events do not cause repeated flips | Held-Space fix is present in code; teacher credited the fix |
| 4 | Reach 20 points | The YOU WIN! screen appears | PASS — screenshot shows SCORE: 20 and the YOU WIN! overlay |
| 5 | Game Over condition | A collision ends the round and displays GAME OVER | Game Over screenshot; full collision sequence not separately recorded |

## Remix 3 — simulated peer feedback and fix

**Note:** The following is a simulated peer-review example for retrospective documentation, not a verbatim quote or a claim that a specific classmate independently reported the issue.

**Simulated feedback:**
- Holding the Space key may trigger repeated keyboard inputs.
- The controls should respond once per fresh press rather than repeatedly while the key is held.
- The victory screen should still appear correctly when the player reaches 20 points.

**Problem being addressed:** Repeated keydown events while Space is held could cause the gravity action to trigger more than once.

**Fix implemented:** The keyboard handler checks `event.repeat`. When the event is an automatic repeat, the game ignores it. This allows a fresh Space press to trigger the action without repeated keydown events triggering it again and again.

**Retrospective reflection:** This example highlights why peer review and testing unusual input behavior are useful. The held-key guard makes keyboard input more predictable. The teacher's Remix 3 feedback confirms that the held-Space fix was visible, while noting that actual peer discovery was not verifiable.

## Remix 3 — in-class demo and explanation

**Teacher feedback:** The demo and explanation were not verifiable in the submission.

**Short demo script:**
1. "This is Gravity Runner. The player uses Space or a click/tap to flip gravity and avoid obstacles."
2. "The goal is to survive and reach 20 points."
3. "The issue addressed was that holding Space could cause repeated keydown events."
4. "The fix checks whether the keyboard event is an automatic repeat. If it is, the game ignores it."
5. "I can demonstrate the intended behavior by starting a round, pressing and holding Space, then releasing it and pressing Space again. Each fresh press should trigger one response."
6. "At 20 points, the game should show the victory screen."

**Demo record to complete after presenting:**
- Date/class period: [Add the actual date/class period]
- What was demonstrated: [Record what was actually shown]
- Explanation given: [Summarize what was actually explained]
- Evidence: [Add an accepted teacher observation, class presentation record, or permitted screenshot/video]

The script is preparation, not proof that the demo has already happened.

## Screenshot evidence in the repository

| Evidence | What it shows | File |
|---|---|---|
| Start screen | Game title, instructions, and START GAME button | `screenshots/01-start-screen.webp.png` |
| Victory screen | SCORE: 20, BEST: 20, and YOU WIN! overlay | `screenshots/02-you-win.webp.png` |
| Game Over screen | Game Over state | `screenshots/03-game-over.png.png` |
| Held-Space evidence | Screenshot supplied for the held-Space test/fix | `screenshots/04-held-space-test.png.png` |

## Source-code review notes
These are code-review observations, not substitutes for live testing:
- The keyboard handler checks `event.repeat` and ignores repeated keydown events.
- A fresh Space press can flip gravity during an active round.
- The Game Over path displays the Game Over overlay.
- The victory condition is set to 20 points and displays the YOU WIN! overlay.
- The Play Again button calls `startGame()`.
- The canvas has a pointer handler for tap/click input.
- A CSS media query adjusts the layout at narrow widths.

## Remaining evidence checklist
- [ ] Present the game and explain the issue/fix in class.
- [ ] Record when the demo happened and what was shown.
- [ ] Add permitted evidence of the demo if the teacher accepts it.
- [ ] If a real classmate reviews the fix, add their actual observation and the retest result.

## Limitations
The repository contains four screenshots, and the teacher credited the held-Space fix. The simulated peer-feedback section is explicitly labeled as an example and is not proof of a real classmate discovering the problem. The original detailed notes for the five checks and proof of the in-class demo were not available for this update. Code review and a prepared demo script do not prove those activities occurred.
