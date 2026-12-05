# Phase 09 — Scoring and performance evaluation

## Goal
Define a fair scoring model that rewards thoughtful play across the confluent-canal carillon rather than rapid or repeated inputs.

## Planned scoring signals
- **Harmonic chords:** award points when the player rings the required tuned-bell chord correctly.
- **Acoustic gate progress:** reward opening gates through the intended harmonic sequence.
- **Balanced throughput:** recognize steady distribution between the two output chutes instead of allowing one chute to dominate.
- **Silt maintenance:** reward clearing or avoiding silt-related blockages before they interrupt canal flow.
- **Efficiency:** provide a modest bonus for completing an objective with fewer wasted strikes and without repeated button-mashing.

## Player feedback
- Show a clear score total and a short breakdown after each objective.
- Give immediate visual or text feedback for a correct chord, an unbalanced chute, or a blocked gate.
- Keep feedback understandable so players can learn why points were gained or missed.

## Fairness rules
- Do not award points for repeated strikes that do not contribute to a valid chord.
- Avoid making speed the only path to a high score.
- Keep the scoring rules consistent between attempts.

## Checkpoint checklist
- [x] Identify the gameplay actions that should affect score.
- [x] Define feedback for successful and unsuccessful actions.
- [x] Record anti-spam and fairness rules.
- [ ] Implement the scoring system in the game.
- [ ] Test score totals across successful, partial, and failed runs.

> **Status:** This is a design checkpoint only. The scoring system is planned here; it has not been implemented or tested in the playable game.
