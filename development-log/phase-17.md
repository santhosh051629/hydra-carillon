# Checkpoint 17: Final objective flow and player guidance

This checkpoint reviews how the simulation communicates its objectives and guides players through a complete level.

## Focus
Clarify the sequence from inspecting the canal network to striking bells, forming the required chord, opening acoustic gates, balancing both output chutes, and completing the level.

## Guidance requirements
- Present the current chord requirement in a persistent, readable HUD area.
- Distinguish available, active, and locked bells with clear visual states.
- Explain why a chord or gate action failed without relying on sound alone.
- Show both chute throughput values and the target balance at all times.
- Introduce the second level's additional hazards through concise in-game instructions.
- Provide a clear completion summary with score and a replay option.

## Validation checklist
1. Start each level and confirm the immediate objective is understandable.
2. Trigger an incorrect chord and verify that feedback explains the mismatch.
3. Open a gate and confirm the next objective becomes visible.
4. Check that both chute values remain readable during active play.
5. Complete a level and confirm the result summary matches the final score.

## Project context
Hydra Carillon is a strike-driven 2D simulation set in braided delta aqueducts. Players ring tuned bells to unlock acoustic gates while balancing flow between two output chutes and avoiding silted floodgate locks.

## Review outcome
This is a documentation and validation-planning checkpoint. It does not claim that interface changes have been implemented or that the listed checks have been executed.
