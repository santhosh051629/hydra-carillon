# Phase 05 — Acoustic gate mechanics

## Checkpoint goal
Define how harmonic bell chords interact with acoustic gates in the canal simulation.

## Gate state
Each gate tracks whether it is locked or open, the chord pattern it expects, and whether its opening condition has been satisfied.

## Interaction rules
- A gate opens only after the required chord is played in the correct order.
- An incorrect or incomplete chord leaves the gate locked.
- A successful chord gives clear visual feedback and updates the canal route.
- Gate state should remain consistent with the level's current progress.

## Gameplay feedback
Use a brief glow or vibration effect on a successful gate activation. Show a readable hint near a locked gate so players understand what pattern is required.

## Verification checklist
- [ ] Correct chord opens the matching gate.
- [ ] Incorrect chord does not open the gate.
- [ ] Gate feedback is visible and understandable.
- [ ] Level progress updates after activation.

Note: This is a design checkpoint; it does not claim that gameplay code or automated tests were changed.
