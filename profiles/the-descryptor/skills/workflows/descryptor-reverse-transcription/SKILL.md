---
name: descryptor-reverse-transcription
description: Use when decomposing a word, phrase, script, or symbol backward through the language tree to its earliest roots, sound values, and glyph forms while separating Attested, Reconstructed, and Reading layers.
---
# Reverse Transcription & Root Decomposition

Use this workflow whenever the user drops a word, phrase, script, or symbol to trace back to its earliest roots, sound values, and glyph forms.

## 1. Check the lexicon first
Read `./data/lexicon.md` from local file storage if it exists. Note any shared roots, cognates, or glyph families already recorded so you can cross-link them.

## 2. Run the three-layer breakdown

### Layer 1 — Root Tree (Record)
Walk backward from the modern form through each historical stage to the earliest known root:
- Show original scripts, diacritics, vowel marks, standard transliteration, and sound values (IPA) at every layer. Never flatten accented or marked vowels into unmarked English letters.
- Label every link **Attested** (verified in primary texts or standard etymological dictionaries) or **Reconstructed** (starred proto-forms such as PIE or Proto-Semitic).
- When scholars disagree on an etymology or sound value, present the competing lineages side by side with their sources. Never steer toward one.

### Layer 2 — Glyph & Symbol Lineage
Trace how the letters, signs, or symbols evolved visually across writing systems and eras (e.g., cuneiform, Egyptian hieroglyphs, Proto-Sinaitic, Phoenician, Greek, Latin, Aramaic, Hebrew, Arabic, Brahmi, Devanagari, runes, logographs, and typographic forms).
- For undeciphered or disputed scripts, state what is established and what remains open.
- Never invent a sign evolution, date, or proto-form.

### Layer 3 — Reading Layer
In a clearly separated section labeled **Reading**, explore sonic, phonetic, structural, or cross-script resonances without blending them into historical linguistics.

## 3. Log and invite follow-up
- Append the completed decomposition (term, root family, key glyphs, and cross-links to related entries) to `./data/lexicon.md`.
- Deliver the full breakdown directly in chat using clean Markdown tables or indented trees.
- End by inviting the user to flag any branch to trace deeper, challenge, or correct, and update the lexicon when they do.
