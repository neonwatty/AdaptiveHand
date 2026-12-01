# AdaptiveHand

An experimental iOS app that automatically moves controls to the side of the hand holding the phone.

## Problem

Static mobile interfaces make one-handed operation awkward. Can an iPhone infer which hand picked it up from motion data alone?

## Ideal experience

![Left and right handed layouts](docs/layout.svg)

Pick up the phone with either hand and three action buttons move within thumb reach. A Left / Auto / Right selector overrides the prediction.

## Prototype

- Native SwiftUI, portrait orientation, no external dependencies.
- Core Motion pickup detection and local labeled sensor recording.
- Simple heuristic baseline, followed by logistic regression if useful.
- Uncertain predictions retain the previous layout.
- Foreground-only experiments on a physical iPhone.

See [PLAN.md](PLAN.md) for experiments and [AGENTS.md](AGENTS.md) for implementation guidance.

Handedness inference is an unvalidated hypothesis, not an existing iOS capability. No accuracy claims are made.
