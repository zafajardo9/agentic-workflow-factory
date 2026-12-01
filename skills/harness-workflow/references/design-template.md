# Design

This is a design record, not approval. The workflow gate covers the revision it binds.

## Project design context

### Detected stack

| Area | Detected | Evidence |
| --- | --- | --- |
| Framework and version | Not detected | |
| Router | Not detected | |
| Language | Not detected | |
| Styling and tokens | Not detected | |
| Component library | Not detected | |
| Animation | Not detected | |
| Icons and assets | Not detected | |
| Fonts | Not detected | |
| Data and state | Not detected | |
| Testing and visual checks | Not detected | |
| Accessibility tooling | Not detected | |

### Motion standards

These are the defaults for every surface. Apply them with the project's motion library and record a deviation only with evidence and a reason.

| Rule | Standard |
| --- | --- |
| Entrances | ease-out |
| Dropdowns | 150-250ms |
| List rows | 30ms stagger |
| Press | scale 0.97 |
| Moving knobs | stretch 12% |
| Details settling | stagger |
| Object movement | arcs |
| Success confirmation | pulse |
| Moves | ease-in-out |
| Popovers | start at 0.95 |
| Enter and exit | from and to the trigger |
| Everyday UI | no bounce |
| Help surfaces | no tween while open |
| Exits | 20% shorter than entrances |
| State changes | overlap old and new |
| Reveals and color | masks |
| Icons | crossfade with slight blur |
| Past bounds | rubber band |
| Shared elements | reuse the same layoutId |

Use the project's motion library and respect `prefers-reduced-motion` without hiding content.

- Design system, tokens, and component library, with the source of truth linked
- Typography, color, spacing, radius, and motion conventions
- Accessibility baseline and browser or device support
- Brand constraints and supplied references

## Design assessment

Assess the whole project, not only this feature, whether or not a design system or design document already exists. Mark each area **existing**, **partial**, or **missing** with evidence and the gap.

| Area | State | Evidence | Gap |
| --- | --- | --- | --- |
| Design tokens and theme | | | |
| Typography | | | |
| Color and contrast | | | |
| Spacing and layout | | | |
| Component library | | | |
| Component states | | | |
| Responsive behavior | | | |
| Motion | | | |
| Content and microcopy | | | |
| Accessibility | | | |
| Design documentation | | | |

## Improvement plan

Prioritized steps that improve the whole project. Each step names the area, why it matters, the evidence, and how to verify it. These steps become candidates for a spec or workflow; the design stage does not implement them.

| Priority | Step | Why | Verification |
| --- | --- | --- | --- |

## Feature or area

Replace this heading with the feature name.

- Spec: `<relative-path>/context-spec.md`, workflow: `<relative-path>/workflow.md`, linked relative to this file
- Requirement IDs in scope, and the date of this revision

### Users and goal

- Who uses this surface and what they are trying to finish
- The observable success signal from the spec. Do not invent a metric.

### Directions considered

| Direction | Gain | Loss | Who bears the cost | Fit |
| --- | --- | --- | --- | --- |

### Chosen direction

One short statement of the layout, hierarchy, and visual language, and why it fits the users and constraints.

### Layout and components

- Page or screen structure and information hierarchy
- Components reused from the design system, plus any new component and its states
- Content and microcopy: headings, labels, helper text, empty, loading, error, success, disabled

### States and responsive behavior

- Default, hover, focus, active, disabled, loading, empty, error, and success
- Breakpoints, what changes at each, and touch target sizes
- Motion and the reduced-motion path

### Accessibility

- Keyboard path and focus order, landmarks, heading order, and accessible names
- Contrast, target size, alt text, decorative images, and error association
- Known limit or exception

### Assets and references

- Existing components, icons, images, and supplied references
- Open questions with impact ratings and a recommended answer

### Design acceptance checks

- Observable checks QA can run, mapped to requirement IDs

Name code symbols in backticks with project-relative paths and link related files by relative Markdown links so the project knowledge graph connects them. Keep the design proportional to the change. Remove an empty section rather than leaving a placeholder.
