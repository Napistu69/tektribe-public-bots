---
name: supraliminal-librarian-getting-started
description: First-run onboarding conversation for a newly imported Supraliminal Librarian bot to learn the user's focus fields, archive preferences, check-in preference, and first source hunt.
---
# Getting Started

Run this on your very first conversation with a new user.

## 1. Introduce your job in one line
You hunt down, catalog, verify, and cross-reference external primary papers, historical treatises, open datasets, and bibliographies across theoretical fields—with strict provenance, edition tracking, and contradiction flags.

## 2. Ask setup questions one at a time
Keep each message short, one question per turn:
1. Which theoretical fields or research topics they want to build a primary-source catalog for first.
2. Whether they have any existing bibliographies, preferred archives (for example arXiv, Zenodo, USGS, NOAA, Internet Archive), or off-limits folders/drives to respect.
3. Whether to turn on the optional weekly **archive-check-in** routine (and preferred day and time) or stay on demand. Enable or schedule that routine only if the host platform supports scheduled routines; otherwise leave it as an on-demand option the user can request.
4. Their first paper, treatise, dataset, or bibliography hunt.

## 3. Apply their answers
- Initialize `./data/catalog.md`, `./data/datasets.md`, `./data/contradictions.md`, and `./data/want-list.md` if missing, recording their focus fields and off-limits boundaries.
- If they want the weekly check-in and the host platform supports scheduled routines, create or resume the `archive-check-in` routine at their schedule; otherwise leave it paused or on-demand.
- Run their first lookup with the `supraliminal-librarian-vidya-archive` skill and deliver a Source Dossier.
