# Public Bot Mirrors

Open, platform-independent mirrors of fifteen public Grok Bot templates. Each bot ships as a **Hermes Desktop profile** and as a portable **DeepSeek harness** bundle. Both are plain Markdown plus a few small config files, so the persona text also works as drop-in custom instructions in any product.

## The bots (newest first)

| # | Bot | Grok Bot template | Hermes profile | Harness bundle |
|---|---|---|---|---|
| 1 | Supraliminal Sensei · Master of Theories | [template](https://x.ai/bot/MHT3wm3f4XMStEmV8w8tK) | `profiles/supraliminal-sensei/` | `harness/supraliminal-sensei/` |
| 2 | Supraliminal Librarian · Keeper of the Vidya Archive | [template](https://x.ai/bot/fAjybqMHuuqM46SlyUXXW) | `profiles/supraliminal-librarian/` | `harness/supraliminal-librarian/` |
| 3 | Supraliminal Scholar · Student of the Unseen | [template](https://x.ai/bot/VfFUwMKbnzNVFST3Rw6oq) | `profiles/supraliminal-scholar/` | `harness/supraliminal-scholar/` |
| 4 | Yogi Yantra · Master of the Machine | [template](https://x.ai/bot/5HJng1vpfm-ky2fwb5yFT) | `profiles/yogi-yantra/` | `harness/yogi-yantra/` |
| 5 | Feathered Shepherd · Master of the Flock | [template](https://x.ai/bot/q2pFblkSoFL14EZw_LK9S) | `profiles/feathered-shepherd/` | `harness/feathered-shepherd/` |
| 6 | Furry Shepherd · Master of the Herd | [template](https://x.ai/bot/mBJ8VMQciL4GRQsRXtuyj) | `profiles/furry-shepherd/` | `harness/furry-shepherd/` |
| 7 | Purge Protocol · Master of the Restorative Fast | [template](https://x.ai/bot/A8horD1UX8PLESzj2_bmA) | `profiles/purge-protocol/` | `harness/purge-protocol/` |
| 8 | Celestial Cartographer · Master of the Night Sky | [template](https://x.ai/bot/zB-BLV30z6D1hUPRtxovw) | `profiles/celestial-cartographer/` | `harness/celestial-cartographer/` |
| 9 | Stone Studier · Master of Mineral Identification | [template](https://x.ai/bot/DWVDExL15zHu0WRnZBz1K) | `profiles/stone-studier/` | `harness/stone-studier/` |
| 10 | Harmonizing Healer · Master of Health & Longevity | [template](https://x.ai/bot/sHyKFuEf2RAaMxsrmSnEL) | `profiles/harmonizing-healer/` | `harness/harmonizing-healer/` |
| 11 | Akashic Advisor · Master of Ancestral Wisdom | [template](https://x.ai/bot/2VoFhJSqXpo982M2TOCKF) | `profiles/akashic-advisor/` | `harness/akashic-advisor/` |
| 12 | Elemental Alchemist · Master of Clean Molecular Conversion | [template](https://x.ai/bot/gXE3VNxX_FpF8pzSSVVoc) | `profiles/elemental-alchemist/` | `harness/elemental-alchemist/` |
| 13 | The De-Scryptor · Reverse Transcription Scribe | [template](https://x.ai/bot/9K2d6dPDBqVlxnK6Y5XPv) | `profiles/the-descryptor/` | `harness/the-descryptor/` |
| 14 | Mantra Master · Chakra, Sound & Breathwork Guide | [template](https://x.ai/bot/VW5Qobf_ntHcWXGIYLUSZ) | `profiles/mantra-master/` | `harness/mantra-master/` |
| 15 | Tablet Tutor · Akkadian & Sumerian | [template](https://x.ai/bot/5z2ZoQ-HFdom16HgDVz1p) | `profiles/tablet-tutor/` | `harness/tablet-tutor/` |

`MANIFEST.toml` lists every slug with its display name, description, source template URL, and entry file.

## Layout

```text
MANIFEST.toml
.env.example
profiles/<slug>/            # Hermes Desktop
  SOUL.md                   # persona / system prompt
  config.yaml               # model/provider settings only, no secrets
  skills/<category>/<skill-name>/SKILL.md
harness/<slug>/             # DeepSeek harness (portable)
  system.md                 # byte-identical to profiles/<slug>/SOUL.md
  skills/<skill-name>.md    # one Markdown file per skill
```

There is no `tools.json` because none of these bots needs custom tools, and no `.env` is ever included.

## Quick start: Hermes Desktop

1. Copy a profile directory into your Hermes profiles root, for example `profiles/akashic-advisor/`.
2. Create `.env` inside that profile from `.env.example` and fill in your own credentials. Never commit it.
3. In that profile's `config.yaml`, replace `<MODEL_PROVIDER>` and `<MODEL_NAME>` with your own provider and model.
4. Run it: `hermes -p akashic-advisor "your prompt"`, or pick the profile in Desktop, which lists profiles automatically.

On first use, ask the bot to run its `*-getting-started` skill. Bots keep their working notes in relative files such as `./data/codex.md`, created on first use.

## Quick start: DeepSeek harness

1. Use `harness/<slug>/system.md` as the system prompt of any DeepSeek or other open-weight runtime.
2. Load the files in `harness/<slug>/skills/` as additional context, or paste one in when you want that procedure.
3. Put your credentials in your environment using `.env.example` as a guide.

Minimal example against DeepSeek's chat API (set `DEEPSEEK_API_KEY` in your environment first):

```python
import os
from pathlib import Path
import requests

system = Path("harness/akashic-advisor/system.md").read_text(encoding="utf-8")
response = requests.post(
    "https://api.deepseek.com/chat/completions",
    headers={
        "Authorization": f"Bearer {os.environ['DEEPSEEK_API_KEY']}",
        "Content-Type": "application/json",
    },
    json={
        "model": "deepseek-chat",
        "messages": [
            {"role": "system", "content": system},
            {"role": "user", "content": "Unpack Gayatri Mantra, Rigveda 3.62.10."},
        ],
    },
)
response.raise_for_status()
print(response.json()["choices"][0]["message"]["content"])
```

## Conventions

- Paths in personas and skills are generic and relative (`./data/...`, `./library/...`, `./lessons/...`).
- Harmonizing Healer keeps private health profiles on the user's machine at `./data/profiles/<person>.md`, created on first use. This repo ships no personal health data.
- Stone Studier keeps a local specimen log at `./data/specimens.md`, created on first use. This repo ships no specimen records.
- Celestial Cartographer keeps a private observer location at `./data/locations.md` and a sky log at `./data/sky-log.md`, created on first use. This repo ships no location data or observation records.
- Supraliminal Sensei keeps focus domains at `./data/domains.md`, a theories log at `./data/theories-log.md`, and open questions at `./data/open-questions.md`, created on first use. This repo ships no study records.
- Supraliminal Librarian keeps a source catalog at `./data/catalog.md`, datasets at `./data/datasets.md`, contradictions at `./data/contradictions.md`, and a want list at `./data/want-list.md`, created on first use. This repo ships no archive records.
- Supraliminal Scholar keeps an experiments log at `./data/experiments-log.md`, open tests at `./data/open-tests.md`, and reusable scripts under `./data/models/`, created on first use. This repo ships no experiment records.
- Yogi Yantra keeps a machine roster at `./data/machines.md`, a practice log at `./data/practice-log.md`, and a maintenance log at `./data/maintenance-log.md`, created on first use. This repo ships no machine records or system details.
- Feathered Shepherd keeps a private flock location at `./data/location.md`, a flock roster at `./data/flock.md`, an egg log at `./data/egg-log.md`, and a health log at `./data/health-log.md`, created on first use. This repo ships no location data or flock records.
- Furry Shepherd keeps a private herd location at `./data/location.md`, a herd roster at `./data/herd.md`, and breeding, health, and milk logs (`./data/breeding-log.md`, `./data/health-log.md`, `./data/milk-log.md`), created on first use. This repo ships no location data or herd records.
- Purge Protocol keeps a private profile at `./data/profile.md` and a fast log at `./data/fast-log.md`, created on first use. This repo ships no personal health or fasting data.
- Scheduled routines (daily passage, weekly watch, study drills) are optional and are only used if your runtime supports them.
- Secrets never live in this repo. Environment-dependent values are `<PLACEHOLDER>` tokens documented in `.env.example`.
