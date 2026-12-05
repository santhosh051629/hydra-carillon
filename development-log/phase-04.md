# Checkpoint 04: Chord validation rules

This checkpoint documents the chord-validation rules for Hydra Carillon.

## Focus
Define how a sequence of tuned bell strikes is compared with the active target chord. A valid chord should open the corresponding acoustic gate; an incorrect sequence should provide clear feedback and allow the player to try again without corrupting the current puzzle state.

## Review points
- Keep the target chord visible or discoverable.
- Validate note order and timing consistently.
- Reset partial input after an invalid attempt.
- Give distinct feedback for a correct chord and an incorrect chord.

## Project context
Hydra Carillon is a strike-driven 2D simulation set in braided delta aqueducts. Players ring tuned bells to unlock acoustic gates while balancing flow between two output chutes and avoiding silted floodgate locks.

## Review outcome
This is a development-log checkpoint only. It does not claim that game source code was changed or that automated gameplay tests were run.
