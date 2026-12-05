# Phase 06 — Water flow and canal routing

## Checkpoint goal
Describe how opening acoustic gates changes water movement through the braided canal network.

## Flow model
- Represent each canal segment with a current water level and a maximum capacity.
- Water moves from connected upstream segments toward available downstream space.
- Opening a gate enables flow through its connected passage.
- A locked gate blocks that passage without deleting the water already in the canal.

## Routing feedback
Show the direction of flow with moving surface highlights or small floating markers. When a route is blocked, make the obstruction visually clear.

## Gameplay considerations
Keep the two output chutes independent so players can observe how routing choices affect each destination. Avoid sudden unexplained changes in water level.

## Verification checklist
- [ ] Water flows only through connected open passages.
- [ ] Locked gates stop flow through their passage.
- [ ] Water levels remain within the defined capacity.
- [ ] Players can distinguish the two output routes.

Note: This is a design checkpoint only; it does not claim that simulation code or automated tests were changed.
