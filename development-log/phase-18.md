# Phase 18 — Release Readiness and Final Regression Checklist

## Purpose
Consolidate the checks required before treating Hydra Carillon as a playable release candidate. This checkpoint records a validation plan; it does not claim that the checks have been run.

## Core gameplay checks
- Confirm the player can understand the strike-driven bell interaction from the opening guidance.
- Verify each bell responds consistently to the intended strike input.
- Check that valid harmonic chords unlock the corresponding acoustic gates and invalid sequences do not.
- Confirm both output chutes receive their intended flow and that the balancing objective is understandable.
- Verify silted floodgate states communicate their effect and can be handled through the intended gameplay loop.
- Check that level completion, failure, timer, score, and restart states transition cleanly.

## Presentation and usability checks
- Keep the objective, current gate state, chute balance, timer, and score readable during play.
- Ensure audio or visual feedback distinguishes a successful chord, an incorrect strike, a gate opening, and a hazard state.
- Check that instructions remain clear without obscuring the canal play area.
- Review keyboard and pointer interactions, including repeated input and restart behavior.

## Regression scenarios
1. Start a fresh run and complete the guided introduction.
2. Attempt an incorrect chord, then recover with the correct sequence.
3. Open an acoustic gate and verify flow changes as expected.
4. Route flow through both chutes and check the balancing condition.
5. Trigger a silted floodgate condition and verify the intended response.
6. Complete a level, restart, and confirm no previous state leaks into the new run.
7. Allow the timer or resource limit to expire and verify the failure/retry path.

## Release gate
A release candidate should not be considered ready until the above scenarios have been executed in the actual game build, defects are recorded, and critical gameplay or restart issues are fixed. Record platform/browser coverage and any known limitations alongside test results.

## Status
Planning/documentation checkpoint only. No source-code implementation, playable build, automated test run, or manual regression result is asserted by this file.
