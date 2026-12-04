# Gravity Runner — Testing and Remix Evidence

## Project summary
The held-Space victory-screen fix is present in the game code. The teacher's Remix 2 feedback credited this fix. The Remix 3 feedback also confirms the fix was visible, but says the peer-discovery evidence and in-class demo/explanation could not be verified.

This report separates what is visible in the repository from what still needs to be demonstrated or confirmed. It does not claim that a classmate found the bug or that an in-class demo occurred without supporting details.

## Test environment
- Game file: `index.html`
- Evidence date: December 2026
- Browser and version: Not recorded
- Classmate tester: Not recorded

## Five testing checks
The earlier teacher feedback said five checks were not documented. The original individual notes are not available here, so these are listed as relevant checks—not as five verified live-test results. Fill in the actual observation for each check if you performed it.

| # | Check | Expected result | Evidence currently available |
|---|---|---|---|
| 1 | Start the game | The game begins | Start-screen screenshot; live interaction result not separately recorded |
| 2 | Press Space during gameplay | Gravity flips | Source code contains a Space-key handler; live observation not separately recorded |
| 3 | Hold Space during gameplay | Repeated keydown events do not cause repeated flips | Held-Space fix is present in code; teacher credited the fix |
| 4 | Reach 20 points | The YOU WIN! screen appears | PASS — screenshot shows SCORE: 20 and the YOU WIN! overlay |
| 5 | Game Over condition | A collision ends the round and displays GAME OVER | Game Over screenshot; full collision sequence not separately recorded |

## Remix 3 — peer-found problem and fix

**What the teacher could verify:** The held-Space victory-screen fix was visible in the project.

**What the teacher could not verify:** That a classmate found or reported the problem before the fix.

**Peer evidence to complete (use only the real details):**
- Classmate's name: [Add name if permitted]
- What the classmate noticed: [Describe what they actually noticed]
- How they reported it: [In person, during peer review, or other real method]
- What I changed: I added/used a guard for repeated keyboard events so holding Space does not trigger the action repeatedly.
- How I checked the fix: [Add the actual retest result and evidence]

If no classmate originally found the problem, do not label this as a peer-discovered bug. Explain that the fix was independently identified and ask the teacher whether another peer review can satisfy the criterion.

## Remix 3 — in-class demo and explanation

**Teacher feedback:** The demo and explanation were not verifiable in the submission.

**Short demo script to use when presenting the actual game:**

1. "This is Gravity Runner. The player uses Space or a click/tap to flip gravity and avoid obstacles."
2. "The goal is to survive and reach 20 points."
3. "The issue I fixed was that holding Space could cause repeated keydown events."
4. "The fix checks whether the keyboard event is an automatic repeat. If it is, the game ignores it."
5. "I can demonstrate the fix by starting a round, pressing and holding Space, then releasing it and pressing Space again. The intended behavior is one response per fresh press."
6. "At 20 points, the game should show the victory screen."

**Demo evidence to add after presenting:**
- Date/class period: [Add actual date/class period]
- What was demonstrated: [List what you actually showed]
- What explanation you gave: [Summarize what you actually explained]
- Evidence: [Add a teacher observation, class presentation record, or permitted screenshot/video if available]

The script is preparation, not proof that the demo has already happened. Do not mark the demo complete until it has actually been presented.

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

## Classmate playtest reflection
A retrospective feedback summary was previously drafted for reflection. It is not a verbatim classmate quote and should not be treated as evidence that a classmate discovered the held-Space bug.

**Possible reflection topics to confirm with the actual classmate:** clarity of controls, difficulty progression, obstacle visibility, and whether the gravity mechanic is understandable.

## Remaining evidence checklist
- [ ] Add the real classmate's observation if they identified the held-Space problem.
- [ ] Record the actual retest after the peer feedback.
- [ ] Present the game and explain the issue/fix in class.
- [ ] Record when the demo happened and what was shown.
- [ ] Add permitted evidence of the demo if the teacher accepts it.

## Limitations
The repository contains four screenshots, and the teacher credited the held-Space fix. The original detailed notes for the five checks, proof of peer discovery, and proof of the in-class demo were not available for this update. Code review and a prepared demo script do not prove those activities occurred.
