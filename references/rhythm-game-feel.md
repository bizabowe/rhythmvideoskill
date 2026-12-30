# Rhythm Game Feel and Visual Escalation

## Reference Mechanics

Borrow proven arcade feedback loops rather than inventing generic particle effects:
- **Groove Coaster**: Escalate score multipliers (`x1` -> `x4` -> `x8` -> `x16`) and visual intensity across stages as the combo climbs.
- **Patapon**: Tie background crowd density, mascot expressions, and environment shifts directly to streak state.
- **Taiko no Tatsujin**: Differentiate note types and lane colors so strongly that players read patterns in peripheral vision.
- **Rhythm Doctor**: Freeze the note approach clock during a musical dropout to set up high-impact returns.
- **Beat Saber**: Pair every hit with directional pixel sparks, pad flash, and crisp synthesized audio feedback.

## Note Projection and Fake-Outs (`engine.py`)

Compute each note's screen position backward from its hit frame using an **approach clock**:

```python
def travel(f):
    return f - sum(max(0, min(y - x, f - x)) for x, y in freezes)
```

- Map normalized depth `z` from `0` (horizon, `y ≈ 193`, half-width `~11 px`) to `1` (impact pads, `y ≈ 303`, half-width `~55 px`) and project road curves behind fixed pads (`cx(h, z) = center_x + (h - center_x) * (1 - z)^2`).
- Keep `scenery_clock` independent (integrating `2.5x` cruise speed with `3.5x` eased boosts on drops, paused during freezes) so camera speed changes never alter hit timing.

## Note, Hold, and Foot Visuals (`pixel.py`, `cast.py`)

- **Tap notes**: Draw chunky 3D-extruded tiles or discs (bright top face + darker 3D front lip) that widen smoothly with depth `z`.
- **Hold notes**: Draw a full-lane extruded ribbon between the clamped hit pad and the tail `z`, then render the `"HOLD"` label *after* the ribbon so the trail never covers its own text.
- **Doubles (`LR`)**: Style both notes with matching gold/star highlights or a shared visual accent so simultaneous stomps stand out immediately.
- **Foot jump physics**: Lift a foot upward (`y` offset) and shrink its ground shadow before an upcoming beat, then squash it down onto the pad on the hit frame with `^ ^` squinting eyes and impact sparks. Shift expressions (smirk, sweat, wide-eyed shock) and add progressive outfits (chains, jackets, crowns, aura) as stages escalate.

## Legibility Rules at Phone Scale

- **Separate feet and pads**: Keep landing pads fixed in screen space below the road and place the feet cleanly beneath the pads, with the `STEPS` counter centered between them.
- **Clear center lanes**: Keep buildings, kerbs, lamp posts, and cheering civilians on the outer edges of the road so they never cross behind incoming notes.
- **Outline small details**: At `270x480`, 1-pixel limbs or toes vanish against dark asphalt. Give every sprite a 1-pixel dark or contrasting silhouette outline.
- **Scroll direction**: Ensure road dashes and kerb markings move toward the camera in the same direction as approaching notes.
