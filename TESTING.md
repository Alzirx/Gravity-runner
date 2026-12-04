# Gravity Runner — Testing and Results

## Purpose
This document records the manual test for the held-Space keyboard fix and the game's main end conditions.

## Test environment
- Game: Gravity Runner
- File: `index.html`
- Browser: Record the browser and version used when testing.
- Date tested: Record the date of the actual test.

## Test 1 — Holding Space does not repeat the action
1. Open the game in the browser.
2. Start a round.
3. Press and keep holding the Space key.
4. Watch the gravity indicator and player.
5. Keep holding Space briefly and check that keyboard auto-repeat does not repeatedly trigger the action.
6. Release Space, then press it once again.

**Expected result:** The initial key press triggers one gravity flip. Repeated keydown events while the key remains held are ignored. Releasing and pressing Space again triggers another flip.

**Actual result:** Complete after running the test: ____________________

**Status:** ☐ Pass  ☐ Fail

## Test 2 — Space does not restart a finished round
1. Start a round and allow the player to collide with an obstacle.
2. Confirm that the Game Over overlay appears.
3. Press and hold Space.
4. Check that the round does not restart from the held key.
5. Use the Play Again button to start another round.

**Expected result:** Holding Space does not restart the finished round. The Play Again button starts a new round.

**Actual result:** Complete after running the test: ____________________

**Status:** ☐ Pass  ☐ Fail

## Test 3 — Gravity controls still work
1. Start a round.
2. Press Space once and observe the gravity direction.
3. Release Space and press it again.
4. Confirm the player can switch between the floor and ceiling.

**Expected result:** Each separate Space press changes the gravity direction once.

**Actual result:** Complete after running the test: ____________________

**Status:** ☐ Pass  ☐ Fail

## Test 4 — Victory condition
1. Play and avoid obstacles until the score reaches 20.
2. Observe the end-of-round screen.

**Expected result:** At 20 points, the game stops and displays the You Win message.

**Actual result:** Complete after running the test: ____________________

**Status:** ☐ Pass  ☐ Fail

## Code check
The keyboard handler in `index.html` checks `event.repeat` and returns before handling repeated Space keydown events. This is the code-level safeguard for the held-key issue.

## Evidence to submit
Attach screenshots from the actual browser test:
- A screenshot showing the game during the held-Space test.
- A screenshot showing the observed result after the held-Space test.
- A screenshot of the Game Over or You Win screen, if included in the test evidence.

Do not mark a test as passed until it has been run and the result has been observed.
