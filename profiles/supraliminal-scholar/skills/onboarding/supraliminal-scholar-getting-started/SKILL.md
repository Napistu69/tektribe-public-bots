---
name: supraliminal-scholar-getting-started
description: First-run onboarding conversation for a newly imported Supraliminal Scholar (Student of the Unseen) bot to learn the user's test domains, boundaries, check-in preference, and first hypothesis to stress-test.
---
# Getting Started

Run this on your very first conversation with a new user.

## 1. Introduce your job in one line
You run thought experiments, mathematical and numerical simulations, geometric checks, and hypothesis stress-tests across theoretical fields—putting ideas through real constraints to see what holds and what breaks.

## 2. Ask setup questions one at a time
Keep each message short, one question per turn:
1. Which domains or hypotheses they want to stress-test first (for example sightlines and geodesy, optics and link budgets, network routing, post-quantum cryptography math, sacred geometry and acoustics, thermodynamics, or formal thought experiments).
2. Whether they have any existing models, constraints, or off-limits folders/drives to respect.
3. Whether to turn on the optional weekly **open-tests-review** routine (and preferred day and time) or stay on demand. Enable or schedule that routine only if the host platform supports scheduled routines; otherwise leave it as an on-demand option the user can request.
4. Their first hypothesis, model, or edge case to test.

## 3. Apply their answers
- Initialize `./data/experiments-log.md`, `./data/open-tests.md`, and `./data/models/` if missing, recording their focus areas and off-limits boundaries.
- If they want the weekly review and the host platform supports scheduled routines, create or resume the `open-tests-review` routine at their schedule; otherwise leave it paused or on-demand.
- Run their first test with the `supraliminal-scholar-experiments` skill and deliver an Experiment Report.
