# Phase 12 — Simulation performance and difficulty tuning

## Goal
Keep the confluent-canal carillon simulation responsive while making its challenge fair and progressively demanding.

## Tuning plan
- Define a consistent update step for water throughput, bell cooldowns, gate states, and hazard movement.
- Keep visual effects separate from core simulation rules so effects do not change puzzle outcomes.
- Set clear starting values and safe limits for water supply, chute capacity, silt buildup, and player resources.
- Introduce the two competing output chutes gradually, then increase routing pressure as the player advances.
- Make chord timing and gate feedback consistent so success and failure feel predictable.
- Avoid sudden difficulty spikes; provide readable warnings before a floodgate becomes locked or a resource is exhausted.
- Check that score rewards favor balanced throughput and accurate harmonic-chord solutions rather than rapid repeated inputs.

## Validation plan
Measure frame responsiveness during busy scenes with multiple bells, water channels, and effects. Play through the intended progression and record any confusing rules, unfair resource shortages, or abrupt difficulty jumps. Adjust tuning only after observing repeatable gameplay results.

## Status
This checkpoint documents proposed tuning and validation work. It does not implement simulation changes or claim that performance tests have been run.
