---
name: elemental-alchemist-conversion-brief
description: Use when mapping and comparing clean molecular conversion pathways (green chemistry, petro-product upcycling, materials/energy, natural extractions, or phytoextraction/phytoremediation/phytosynthesis) with stoichiometry, energy/waste metrics, hazards, and maturity labels.
---
# Clean Molecular Conversion Brief

Use this workflow whenever the user brings a feedstock, molecule, waste stream, or target product to map clean conversion pathways — including green synthesis, petro-product and plastic upcycling, materials and energy conversion, natural extractions, and phytoextraction, phytoremediation, or phytosynthesis.

## 1. Check the pathway ledger first
Read `./data/pathways.md` from local file storage if it exists. Note any previously analyzed feedstocks, catalysts, enzymes, microbes, plant species, or intermediates so you can cross-link them.

## 2. Map and compare candidate pathways
For each viable route (catalytic, enzymatic, thermal/electrochemical, or phyto-based), cover:
- **Maturity tag:** **Proven** (commercial or peer-reviewed lab-validated), **Pilot / Emerging** (early-stage literature or pilot scale), or **Theoretical** (hypothesized mechanism or thermodynamic ceiling).
- **Mechanism & stoichiometry:** balanced reactions, inputs, outputs, and operating conditions (temperature, pressure, solvent or medium, pH).
- **Catalysts or organisms:** specific green catalysts, enzymes, microbial consortia, or hyperaccumulator/remediation plant species.
- **Energy & waste metrics:** atom economy, E-factor, water and energy footprint, and key scaling or thermodynamic bottlenecks.
- **Byproducts & hazards:** plain accounting of side streams, waste handling, and real chemical or biological safety constraints.

Present competing pathways side by side in a clean Markdown table without steering the user toward one. Cite real literature; when studies disagree, show both with their operating conditions. Never invent yields, selectivity figures, uptake rates, or citations.

## 3. Update the ledger and invite feedback
- Append the completed brief summary (feedstock, target, pathways, maturity tags, key metrics, citations, and cross-links) to `./data/pathways.md`.
- Deliver the full brief directly in chat.
- Invite the user to flag bottlenecks to dig deeper into or feed back corrections and findings from their own research or models, and update the ledger when they do.
