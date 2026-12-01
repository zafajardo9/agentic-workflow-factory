# Motion standards

These are the default motion rules for every frontend surface. Apply them with the project's motion library, keep similar components on the same timings, and respect `prefers-reduced-motion` without hiding content. Record a deviation in `DESIGN.md` only with evidence and a reason.

## Timing and easing

| Rule | Standard | Application |
| --- | --- | --- |
| Entrances | ease-out | Start quickly and settle softly. |
| Moves | ease-in-out | Use for a change of position or size that is not an entrance. |
| Dropdowns | 150-250ms | Keep the whole open and close inside this window. |
| Exits | 20% shorter than the matching entrance | Leaving should feel quicker than arriving. |
| List rows | 30ms stagger | Stagger rows and let details settle with the same rhythm. |
| Success confirmation | pulse once | Do not repeat the pulse; it is confirmation, not attention. |
| Everyday UI | no bounce | Reserve bounce for a deliberate, rare moment. |
| Help surfaces | no tween while open | Keep a help surface stable while the user reads it. |

## Space and scale

| Rule | Standard | Application |
| --- | --- | --- |
| Press | scale 0.97 | Apply on pointer down and restore on release or cancel. |
| Popovers | start at 0.95 | Combine with a short fade; never start below 0.9. |
| Moving knobs | stretch 12% | Stretch in the direction of travel, then settle. |
| Object movement | arcs | Use an arc when the object belongs to a physical metaphor. |
| Past bounds | rubber band | Resist, release, and settle; do not hard-stop. |
| Shared elements | reuse the same `layoutId` | Keep identity across a layout change with the platform equivalent. |

## Continuity

| Rule | Standard | Application |
| --- | --- | --- |
| Enter and exit | from and to the trigger | The surface grows out of, and returns to, the control that opened it. |
| State changes | overlap old and new | Crossfade or overlap so the layout does not jump through empty space. |
| Reveals and color | masks | Use a mask for reveals and color transitions instead of a hard cut. |
| Icons | crossfade with slight blur | Crossfade the outgoing and incoming icon and blur the midpoint. |

## Implementation notes

- **Motion / Framer Motion:** `initial`, `animate`, `exit`, `transition`, `layoutId`, and `AnimatePresence`; keep `transition` values in one shared module.
- **CSS:** `transition`, `@keyframes`, `animation`, and a `prefers-reduced-motion` branch.
- **GSAP:** timelines with `ease` and `stagger`; pause or shorten under reduced motion.
- **React Spring:** config presets for entrance, move, and exit; avoid per-component one-offs.
- **Svelte, Vue, Angular:** use the framework transition primitives and one shared duration scale.

## Review checklist

- Entrance uses ease-out; moves use ease-in-out; exits are shorter than entrances.
- Dropdowns are 150-250ms and popovers start at 0.95 scale.
- List rows stagger at 30ms and details settle with the same rhythm.
- Press scale is 0.97; moving knobs stretch 12%.
- Enter and exit are anchored to the trigger; shared elements reuse `layoutId`.
- State changes overlap; reveals and color use masks; icons crossfade with a slight blur.
- Past bounds rubber-band; everyday UI does not bounce.
- Success pulses once and does not repeat.
- Help surfaces do not tween while open.
- `prefers-reduced-motion` keeps content visible, removes non-essential motion, and leaves feedback intact.
