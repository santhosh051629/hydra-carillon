# Phase 13 — Canal routing edge cases and recovery

## Purpose
Define reliable behavior when water reaches branching canals, blocked channels, or competing outlets.

## Routing rules
- A junction should send water only along channels that are visibly connected and currently open.
- A closed floodgate must stop flow rather than silently redirecting it.
- When multiple outlets are available, show the player which route is active before accepting a bell sequence.
- Avoid creating water or losing it during a route change; account for the amount entering and leaving each channel.

## Recovery and feedback
- If a route becomes blocked, show a clear visual cue at the obstruction and identify the affected outlet.
- Let the player recover by clearing the obstruction or changing the gate state, rather than requiring a full restart.
- Keep feedback consistent across pointer and keyboard interactions.

## Validation cases
1. Send a small flow through a single open channel and confirm it reaches the intended outlet.
2. Close a gate and confirm downstream flow stops.
3. Open an alternate route and confirm flow follows the new connected path.
4. Switch routes while water is moving and check that no water is duplicated or lost.
5. Block one outlet and confirm the other outlet behaves according to the designed junction rules.

## Scope note
This checkpoint records implementation requirements and test cases. It does not claim these routing behaviors have been implemented or tested.
