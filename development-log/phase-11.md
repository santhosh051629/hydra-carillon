# Phase 11 — Accessibility and responsive interface review

## Goal
Make the Hydra Carillon simulation understandable and usable across laptop and mobile screens, including for players who cannot rely on pointer input or audio alone.

## Review checklist
- Provide keyboard alternatives for every important bell, gate, and canal interaction.
- Show clear focus, pressed, selected, disabled, and error states for interactive controls.
- Keep instructions, score, timer, water-flow status, and chute feedback readable at small screen sizes.
- Pair bell tones and other audio cues with visible indicators so sound is never the only source of information.
- Use strong text/background contrast and avoid relying on color alone to communicate canal or gate states.
- Scale the play area and controls without covering important simulation elements on narrow screens.
- Keep motion and feedback purposeful; avoid unnecessary flashing and provide a reduced-motion option where practical.
- Use clear labels and concise instructions for controls and status indicators.

## Validation plan
Review the interface at desktop, tablet, and phone widths. Test the main interactions using keyboard-only navigation as well as touch and mouse. Confirm that important state changes remain understandable with audio muted.

## Status
This checkpoint records a review plan only. These accessibility and responsive improvements have not been implemented or tested by this documentation commit.
