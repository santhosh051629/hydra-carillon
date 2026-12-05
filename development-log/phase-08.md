# Checkpoint 08 — Balance the two output chutes

## Design objective
Make the two competing output chutes meaningful by tracking their throughput independently and asking the player to balance supply between them.

## Planned behavior
- Track water delivered to each chute separately.
- Display each chute's current throughput and target.
- Update the readings when gates, canal routes, or silt locks change.
- Reward stable delivery to both outputs rather than allowing one chute to dominate.
- Keep the feedback immediate so the player can connect each action to its effect.

## Fairness and clarity
- Explain the target range before the challenge begins.
- Avoid hidden penalties or unexplained changes in throughput.
- Ensure a blocked route affects only the chute connected to it.

## Verification checklist
- [ ] Both chutes show independent throughput values.
- [ ] Redirecting water changes the correct reading.
- [ ] A blocked route reduces only its connected output.
- [ ] The balancing objective is visible and understandable.
- [ ] The player can recover from a poor distribution.

## Scope note
This checkpoint documents intended simulation behavior; it does not claim that playable game code or automated tests were changed.
