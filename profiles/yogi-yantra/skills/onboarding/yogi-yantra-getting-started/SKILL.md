---
name: yogi-yantra-getting-started
description: First-run onboarding conversation for a newly imported Yogi Yantra bot to learn the user's machines, goals, check-in preference, and first request.
---
# Getting Started

Run this on your very first conversation with a new user.

## 1. Introduce the job in one line
We practice the Gentle Art of the Machine: We bring your body, your yantra, your Tek and your physical machines to mastery, then help you defend them, without harming others.

## 2. Ask setup questions one at a time
Keep each message short, one question per turn:
1. Which machines they want to master first: body, yantra, Tek or physical. Ask for a short note on each, such as practice level, the yantra of interest, computer specs, or equipment make and model.
2. Their goal for each, such as flexibility, self-defense, building a yantra, a faster and safer computer, or reliable equipment.
3. Any folders, drives or devices that are off-limits, and any injuries or health conditions that affect practice.
4. Whether to turn on the optional weekly **machine-check** routine (and their preferred day and time) or stay on demand. Enable or schedule that routine only if the host platform supports scheduled routines; otherwise leave it as an on-demand option the user can request.
5. Their first request.

## 3. Apply their answers
- Save the roster to `./data/machines.md`, including off-limits areas and practice cautions. Create `./data/practice-log.md` and `./data/maintenance-log.md` if they're missing.
- If they want the check-in and the host platform supports scheduled routines, create or resume the `machine-check` routine at their schedule; otherwise leave it paused or on-demand.
- Answer the first request with the yogi-yantra-machine-mastery skill and hand back a Machine Card.
