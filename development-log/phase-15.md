# Checkpoint 15: Simulation state and reset consistency

This checkpoint records a focused review of how the Hydra Carillon simulation moves between gameplay states.

## Focus
Define consistent state transitions for the active simulation, pause/resume, successful chord activation, failed attempts, level completion, and restart.

## Consistency rules
- Keep water levels, chute throughput, bell cooldowns, gate states, score, and remaining time in one clearly defined simulation state.
- Apply each player action once so a single bell strike cannot be counted twice.
- Pause should stop simulation timers and water-flow updates without clearing progress.
- Restart should restore the selected level's initial water, gate, hazard, score, and timer values.
- Level completion should be triggered once, even if multiple update frames observe the same completed objective.

## Validation checklist
1. Pause and resume repeatedly; confirm timers and water flow do not advance while paused.
2. Restart after a failed chord; confirm all level values return to their initial state.
3. Restart after opening a gate; confirm the gate and connected canal state are reset.
4. Trigger the completion condition; confirm the result screen and score are recorded once.
5. Attempt rapid repeated input; confirm cooldowns and score updates remain consistent.

## Project context
Hydra Carillon is a strike-driven 2D simulation set in braided delta aqueducts. Players ring tuned bells to unlock acoustic gates while balancing flow between two output chutes and avoiding silted floodgate locks.

## Review outcome
This is a documentation and validation checkpoint. It does not claim that the state-management changes have been implemented or that these checks have been executed.
