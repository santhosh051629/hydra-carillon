# Checkpoint 07 — Silt hazards and floodgate locks

## Design objective
Introduce silted floodgate locks as readable hazards in the braided canal network. The player should understand why a chute is losing throughput and have a fair opportunity to clear or route around the obstruction.

## Planned behavior
- Give each lock a clear visual state: clear, accumulating silt, and blocked.
- Reduce water throughput when silt accumulates; a fully blocked lock stops flow through that route.
- Provide a visible warning before a route becomes completely blocked.
- Let the player use the intended strike or routing interaction to clear the obstruction.
- Keep the two output chutes independent so clearing one route does not silently repair the other.

## Balancing and feedback
- Avoid sudden, unexplained flow loss.
- Make blocked routes visually distinct from inactive gates.
- Reward timely maintenance without making the simulation depend on frantic input.

## Verification checklist
- [ ] A clear lock passes water normally.
- [ ] Silt accumulation produces a visible warning.
- [ ] A blocked lock stops only its connected route.
- [ ] Clearing a lock restores its route's throughput.
- [ ] The other output chute retains its own state.

## Scope note
This checkpoint records the intended hazard design. It does not claim that the game implementation or automated tests have been changed.
