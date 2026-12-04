# Gravity Runner — Testing and Results

## Testing summary
The project source was reviewed on December 4, 2026. The repository contains four screenshot files in `screenshots/`. The screenshots document the start screen, victory screen, Game Over screen, and held-Space test evidence.

The teacher's Remix 2 feedback (December 3, 2026) confirms that five checks and a classmate playtest were completed, but says they were not documented in the original submission. The exact observations and classmate comments were not included in the feedback, so they must be added from the original testing notes or recalled accurately. Do not invent results or classmate comments.

## Test environment
- Game file: `index.html`
- Testing/evidence date: December 2026
- Browser and version: Not recorded
- Tester: Student; classmate tester details still need to be added

## Five completed checks — details to record
The teacher confirmed that five checks were completed. Add the actual steps and observed result for each check below. These entries are intentionally left ungraded until the original observations are supplied.

| # | Check performed | Actual result observed | Pass / Fail | Evidence |
|---|---|---|---|---|
| 1 | Add the first completed check from the original Remix 2 testing. | Details needed | Not recorded | Add screenshot or observation |
| 2 | Add the second completed check from the original Remix 2 testing. | Details needed | Not recorded | Add screenshot or observation |
| 3 | Add the third completed check from the original Remix 2 testing. | Details needed | Not recorded | Add screenshot or observation |
| 4 | Add the fourth completed check from the original Remix 2 testing. | Details needed | Not recorded | Add screenshot or observation |
| 5 | Add the fifth completed check from the original Remix 2 testing. | Details needed | Not recorded | Add screenshot or observation |

## Classmate playtest
- Classmate tester: Not recorded
- What the classmate was asked to try: Not recorded
- What worked well, according to the classmate: Not recorded
- What confused or challenged the classmate: Not recorded
- Suggested improvement: Not recorded
- Change made after the feedback: Not recorded / confirm whether a change was made

Add the classmate's real feedback here. Do not invent a name, comments, or playtest results.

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

## Follow-up checks to record if they were part of the five completed checks
Use these only if they match what was actually tested:
1. Start the game and confirm the round begins.
2. Press Space and confirm gravity flips.
3. Hold Space and confirm it does not repeatedly trigger.
4. Reach 20 points and confirm the victory screen appears.
5. Cause a collision and confirm the Game Over screen appears.

## Limitations
The teacher confirms five checks and a classmate playtest happened, but their specific observations were not available when this report was updated. The four screenshots are present in the repository, but screenshots alone do not document every interaction or the classmate's feedback. Complete the two sections above with the real test notes before treating this report as finished.
