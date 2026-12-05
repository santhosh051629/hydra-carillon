# Phase 10 — Testing strategy and validation plan

## Goal
Define repeatable checks for the core confluent-canal carillon loop before expanding the simulation.

## Manual gameplay checks
- Strike each tuned bell and confirm the correct bell responds with clear visual and audio feedback.
- Enter a valid harmonic chord and confirm that the expected acoustic gate reacts.
- Enter an invalid or incomplete chord and confirm that no gate is incorrectly unlocked.
- Route water through both output chutes and inspect whether throughput changes as expected.
- Introduce or encounter silt near a floodgate and verify that the blockage is communicated clearly.
- Restart a run and confirm that score, gate state, water flow, and temporary effects return to their initial values.

## Edge cases
- Rapid repeated strikes must not create duplicate chord completions.
- Simultaneous or near-simultaneous input should not leave the bell state stuck.
- A blocked chute must not silently count as successful balanced throughput.
- Resetting during an animation or feedback effect must not preserve stale state.

## Acceptance criteria
- Each core action produces one predictable state change.
- Invalid input never grants progress.
- The two output chutes report consistent and understandable flow states.
- Restart returns the simulation to a clean starting state.
- The interface communicates success, failure, and blocked conditions.

## Test record template
For each test, record: scenario, steps, expected result, actual result, pass/fail, and notes. Repeat failed tests after a fix.

## Checkpoint checklist
- [x] List core gameplay scenarios.
- [x] Identify important edge cases.
- [x] Define acceptance criteria and a repeatable test record.
- [ ] Execute the tests against the playable build.
- [ ] Record actual results and resolve failures.

> **Status:** This is a testing plan only. No tests are claimed as executed by this documentation checkpoint.
