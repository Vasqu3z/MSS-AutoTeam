# MSS-AutoTeam

Python/Tkinter desktop app that injects Mario Super Sluggers teams into Dolphin RAM for Comets League Baseball match recording.

## Fork & runtime boundaries

- Upstream fork of `STGtheOG/MSS-AutoTeam`; keep diffs minimal and cleanly separable from upstream code.
- Launched in CLB match operations by `Comets-League-Baseball/tools/gameday/settings.local.json` via `uv run --no-project ... python main.py`.
- Local `options.json` and exported team files under `saves/*.json` are machine-local state; keep `saves/readme.md` tracked and avoid committing personal lineup exports.

## Context pointers

- `main.py` — Tkinter UI, Dolphin RAM hooking (`Formationizer.generate_whodeyy_code`), Gecko code copy (`copyGeckoCodes`), and team entry automation.
- `clb_loader.py` — CLB Lineup Builder JSON import/export, `CHARACTER_MAP` (indices `0–76`, matching CLB Player Registry Database IDs), and captain selection.
- `options_manager.py` — local `options.json` persistence (Dolphin `RFL_DB.dat` Mii path, last teams, auto-start toggle).
- `saves/readme.md` — documented CLB Lineup Builder export format.

## Verification

- Syntax check: `python -m py_compile main.py clb_loader.py options_manager.py`
- Contract check: verify `CHARACTER_MAP` and Lineup JSON loading stay aligned with `Comets-League-Baseball` (`bun run verify:contracts` from `Comets-League-Baseball/website`).
- Before calling behavior changes done, confirm Gecko code copy and Dolphin team entry still work end-to-end when Dolphin is available.
