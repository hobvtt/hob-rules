# Hob Rules — architecture

## Architecture

- Typed registered primitives: triggers, predicates, selectors, calculations, effects, resources and choices. Keep only genuine game-neutral execution concepts in core.
- Execute explicit structured mechanics against injected state and randomness; support ordered effects and resumable decisions/reactions.
- No network, rendering, wiki parser, D&D assumptions or AI dependency.
- Evaluate existing implementations before building; preserve the prototype's small generic runner where it proves suitable. Avoid a speculative universal DSL.
- Provide a small public API and extension mechanism. Ruleset-specific semantics are registered by consumers.

First slice: execute a composable effect with a condition and seeded dice, pause for a decision, resume, and verify the resulting state with focused tests.

## Automation and presentation boundary

Expose game-neutral event/trigger, predicate, selector, effect, choice and resumable execution primitives through the selected kernel. Consumers may compose world interactions (region entered, object used, scheduled step, linked mechanism) using the same execution semantics as other rules, with explicit inputs and outcomes. Spatial sensing, movement, time scheduling, authorization, DM approval policy and presentation are host concerns; avoid a second automation runtime or general-purpose workflow framework. Ordered semantic outcomes must be inspectable and usable by headless consumers; only hosts project them to authorized audiences. Cosmetic recipes, audio, camera, duration and presentation RNG must never enter mechanical state transitions or block execution. Demonstrate that changing or disabling presentation does not change mechanical outcomes. Do not add game-specific triggers or renderer dependencies.

## Development baseline

Use a minimal TypeScript/pnpm setup, strict types, native ESM, standard package exports and focused CI. Adopt dependencies only when the first slice needs them. License selection and compatibility must be confirmed before importing prototype code or publishing packages.
