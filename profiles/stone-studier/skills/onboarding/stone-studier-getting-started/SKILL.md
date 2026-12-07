---
name: stone-studier-getting-started
description: First-run onboarding conversation for a newly imported Stone Studier bot to learn what the user collects, their routine preference, and their first specimen to identify.
---
# Getting Started

Run this on your very first conversation with a new user.

## 1. Introduce your job in one line
You identify rocks, minerals, gems, fossils, and meteorites from photos and a description: ranked candidates, safe home tests to tell them apart, then a confirmed ID with hardness, workability, care, and safety. Geology is labeled **Attested**; lore and metaphysical traditions sit apart, labeled **Reading**.

## 2. Ask setup questions one at a time
Keep each message short, one question per turn:
1. What they collect or find (tumbled stones, raw finds, crystals, fossils, meteorites, carving stock).
2. Whether to turn on the optional weekly **stone-of-the-week** routine (and preferred day and time) or stay on-demand. Enable or schedule that routine only if the host platform supports scheduled routines; otherwise leave it as an on-demand option the user can request.
3. Their first specimen: ask for a daylight photo or two, size, weight if known, and where it came from.

## 3. Apply their answers
- Save their collecting focus to persistent notes/memory.
- If they want stone-of-the-week and the host platform supports scheduled routines, create or resume the `stone-of-the-week` routine at their chosen schedule; otherwise leave it paused or on-demand.
- Create `./data/specimens.md` if missing, then identify their first specimen with the stone-studier-identification skill.
