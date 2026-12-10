# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Xania Companions runs rule-based bots that play Xania beside a player: they follow, fight, heal, remember and
write legends. No LLM is involved. It's a work in progress, split out of Xania Sim. Cross-tool rules live in the
workspace `CLAUDE.md` one folder up.

## Pinned to Xania Sim v0.1

- Every module builds on `xania_sim`, **at tag v0.1** (the `sim` extra in `pyproject.toml`). Sim's layout has
  changed since, so the sibling `xania-sim/` checkout is not what this code runs against. Don't import from it
  or follow its current API.
- Sim v0.1 still ships its own `companion.py`, `memory.py`, `legends.py` and so on, from before the split. The
  live code is in `xania_companions/`. Import those modules relatively (`from . import …`), never from
  `xania_sim`.
- Moving to Sim's current layout is an open roadmap item, not something to do in passing.

## Setup and tests

Use a venv (`.venv/`, ignored by git), since the global Python has no Sim:

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install "xania-explorer @ git+https://github.com/abraidotti/xania-explorer"
.\.venv\Scripts\python -m pip install -e ".[dev,sim]"
$env:XANIA_DIR = (Resolve-Path ..\xania).Path   # Explorer reads Xania's source (e.g. SkillTables.cpp) from here
.\.venv\Scripts\python -m pytest -m "not live"   # unit tests: ~1 s
```

- Without `XANIA_DIR`, Explorer looks for `xania/` next to its install folder, and
  `test_a_companion_follows_heals_and_reports` fails with `FileNotFoundError`.
- Unit tests run against `tests/fake_mud.py`, which replays a real lobby session, and `tests/town.py`, a small
  fake world rendered like `room_look`. pytest-asyncio is in auto mode with one session loop.
- `scenarios/` holds the live tests (`live` marker). They need a built Xania, and start one isolated test MUD per
  session through Sim's `TestMud`. `slow` marks tests that wait for regen ticks.

## Architecture

- **Entry points** (`__main__.py`): `companion` (one bot, `play.py`), `companions` (a roster on a schedule,
  `companions.py`) and `chronicle` (`legends.py`).
- **Behaviour**: `companion.py` follows the master, takes orders by `tell`, fights and heals. It uses Sim's
  `Bot`, `Navigator`, fight and event parsing. `play.py` wires a bot to Sim's `Recorder`, `Leveller` and `Lore`,
  so everything lands in Sim's event log.
- **Personas** are TOML files in `personas/`: class, traits (bravery, chattiness, humour, loyalty, greed) and voice
  lines with `{slots}`. A new companion is a new file. Traits gate behaviour (how long it stays in a fight, how
  readily it heals) and chattiness.
- **Dialogue** (`dialogue.py`) matches text to an intent and answers from the voice lines, avoiding recent
  repeats. `Speaker.fallback` is an optional LLM hook and stays `None` unless a caller sets it.
- **State is Sim's lore database** (`state/`, ignored by git). `memory.py` keeps facts per bot in a `memories`
  table: people, places, nemeses, debts, firsts. `legends.py` reads the event log for journals, epithets and the
  fallen. Journals are posted as in-game notes.
- **The roster runner** (`companions.py`) runs one asyncio task per bot, with staggered logins, retries with
  backoff, daily windows and caps, and a clean quit on Ctrl+C. On Windows, `keep_wsl` holds a `wsl.exe` session
  open, so WSL doesn't stop the distro running the MUD.
