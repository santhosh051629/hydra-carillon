# Checkpoint 02: Bell interaction and pointer input

This development checkpoint documents the bell-strike interaction path for Hydra Carillon.

## Focus
Review the bell hit areas, pointer coordinate conversion, and the `strikeBell` interaction path. The intended interaction should map a player's pointer position to the correct tuned bell, trigger the strike response, and provide clear feedback when a bell is selected.

## Review points
- Keep bell hit regions aligned with the rendered bell positions.
- Convert pointer coordinates from the displayed canvas size into the logical game-canvas coordinate system.
- Ignore pointer input when the game is in a menu, won, or lost state.
- Route a valid bell selection through one clear strike handler.

## Project context
Hydra Carillon is a strike-driven 2D simulation set in braided delta aqueducts. Players ring tuned bells to unlock acoustic gates while balancing flow between two output chutes and avoiding silted floodgate locks.

## Review outcome
This checkpoint records the interaction design and review points. It does not claim that game source code was changed or that automated gameplay tests were run.
