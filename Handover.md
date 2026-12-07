---
tags: [handover]
---
# Handover of dex1-1-handheld (thesis end)

**When:** at the end of the thesis or of the Daimler contract, before `dex1-1-handheld` is shared with the company. It is listed in [[Waiting]] under "Thesis end".

**Kept current by:** the weekly cloud audit (Sundays), which runs the check below and adds new hits to section 2.

**Rule until then:** no new vault IDs, vault paths, thesis-repo paths or Claude mentions go into tracked files of `dex1-1-handheld` (local, untracked `.claude/` and `CLAUDE.local.md` are fine, hidden by `.git/info/exclude`). If one is unavoidable, add it to the list below.

## 1. Re-run the check (finds everything, also items added later)

```
cd ~/thesis/dex1-1-handheld
git grep -nEi '\bD[0-9]{2}\b|\bRL[1-6]\b|replay ladder|\bG[0-9]\b|research gap|vault|Agent/|msc-thesis|thesis plan|thesis-plan|daily note|design notes|research gaps|PR #|claude|anthropic|experiments/' -- . ':!*.STL' ':!*.urdf'
git log --format='%h %an <%ae> | %s' | grep -i claude          # authored by Claude
git log --format='%h %B' | grep -i 'co-authored-by: claude'    # co-author lines
git ls-files -o --exclude-standard; git status --ignored --short # local-only files
```

## 2. Known items (snapshot 2026-11-19, from [[2026-11-19 Three-repo consistency audit]])

Vault and thesis references in tracked files:
- [ ] `hardware/controller-grip/README.md:3`: "(vault: D10 Handheld mechanism)"
- [ ] `hardware/dex1-1-reference/README.md:3`: "(vault: D01 Handheld gripper body, D02 Policy camera, D10 Handheld mechanism)"; `:7` "(daily note 2026-11-03)"; `:8` "measurements in vault D10 Handheld mechanism"
- [ ] `hardware/dex1-1-reference/from-unitree-ros/README.md:3`: "(vault: D01 Handheld gripper body, `Agent/Reports/…`, step 2)"
- [x] ~~`hardware/pico-4-ultra-glock-shell/README.md:3`: "(vault: D10 Handheld mechanism)"~~ folder removed by Martyn, 2026-12-02
- [ ] `hardware/pico-4-ultra-scan/README.md:3`: "(vault: D04 Pose tracking, D10 Handheld mechanism)"
- [ ] `software/xr/trigger_udp.py:8`: "(vault: D04 Pose tracking, research gap B7 time sync)"
- [ ] `hardware/PRINT-TEST-QUEUE.md`: the vault note path in the v19 result; "`docs/thesis-plan.md` §7" (§2 intro); "full note in the design notes" (plate 2b); "(vault PR #31)" (joint item); "(thesis plan, handheld design start plan step 3)" (§4); "`experiments/<YYYY-MM-DD>-<name>/`" (intro)

Internal codes and topic names (found 2026-11-24, Repo Cleanup; not caught by the step 1 grep before then):
- [ ] "Replay Ladder" and RL1–RL3 (replay in MuJoCo, against URSim, on the real UR10e): `software/sim/README.md:8,10,30,53,55,67,69`, `software/sim/ur10e_replay.py:1,15,22`, `software/sim/ur10e_replay_rtde.py:1,4,9,10,48,50,53`, `software/xr/pose_log.py:3`; replace with plain names (e.g. "replay in simulation") or keep (company's choice)
- [ ] Research-gap codes G1 (trigger value vs travel) and G8 (does pressing a control move the controller): `software/xr/trigger_log.py:1,10,20`

Found 2026-11-29 (weekly audit; step 1 grep on `main` at 3d12de9). Line numbers of the 2026-11-24 items above have moved; current hits are listed here:
- [ ] Vault decision IDs in code docs: `software/sim/README.md:50` "relative-action choice in the thesis data format (D07 (software and data format))"; `:55` "controller-to-gripper-tip offset (D09 (calibration))"; `:59` "The later recorder writes raw MCAP (D07 (software and data format), 2026-11-23)"; `software/sim/ur10e_replay.py:22` "The controller-to-gripper-tip offset (D09 (calibration)) is not applied"
- [ ] Replay Ladder codes RL1, RL2, RL4, RL5 (replay in MuJoCo, against URSim, gripper during replay, camera + recorder), new since 2026-11-24: `software/recorder/README.md:1` "# Recorder (RL5: camera + recorder)"; `software/config/rl4_robotiq.json:2` "Replay Ladder RL4 setup" (file name `rl4_robotiq.json` too); `software/sim/README.md:11,18,32,57,71,91` (e.g. `:69` "## RL2: replay against URSim on fractal-pc", `:91` "## RL4: gripper during replay"); `software/sim/fetch_models.sh:4` "for RL4"; `software/sim/ur10e_replay.py:45,67,68,219,245,422,452,462,470` (help texts "RL4 setup file", variable `rl4`, default folder `rl1-synthetic/`); `software/sim/ur10e_replay_rtde.py:1,4,9,10,30,53,55,61,66,67,78,82,85,93,100,105,194,196,211-215` (module alias `rl1`, variable `rl4`); `.gitignore:5` "rl1-synthetic/"
- [ ] Research-gap code G1 (trigger value vs travel): `software/config/rl4_robotiq.json:20` "To be revisited with G1 (trigger value vs travel)."
- [ ] Commit subjects with Replay Ladder codes, e.g. 6f02f87 "RL5 recorder: …", 071b957 "RL4: gripper during replay …", 0867f71 "RL2: replay …", 59470b3 "RL1 replay in MuJoCo …" (dropped with a history rewrite or a fresh repository)

- [ ] Found 2026-12-02 (weekly audit; step 1 grep on `main` at dbe322f): gap code G8 (does pressing a control move the controller) in `software/recorder/record.py:27,281`; "G0" and `rl4_robotiq.json` in `software/sync/gripper_sine.py:11`; the Replay Ladder RL1 code in `software/xr/pose_log.py:3` and `software/sim/README.md:57` are listed above (line numbers may have moved)

- [ ] Found 2026-12-06 (weekly audit; step 1 grep on `main` at c2e3fc9, 94 lines): gap code G8 (does pressing a control move the controller) in `software/recorder/README.md:34` "about 1 mm median in the G8 press test". The G8 hits in `software/recorder/record.py` and the G0 / `rl4_robotiq.json` hit in `software/sync/gripper_sine.py` listed on 2026-12-02 no longer show in the grep (not ticked; Martyn checks)

Internal values:
- [ ] `software/xr/trigger_udp.py` usage example: Mac IP `10.36.1.125`; replace with a placeholder
- [ ] UR10e IP `10.36.11.3` in usage examples: `software/sim/README.md:112,113`, `software/sim/ur10e_replay_rtde.py:39,40`; lab PC name `fractal-pc` in `software/sim/README.md` (5 lines) and `software/sim/ur10e_replay_rtde.py` (2 lines); replace with placeholders or keep (company's choice) (found 2026-11-29)
- [ ] Station Jetson ssh host alias in a usage comment: `software/sync/t1_record.sh:3` "ssh -L 8080:localhost:8080 station-jetson"; replace with a placeholder or keep (company's choice) (found 2026-12-06)
- [ ] Personal names in test notes ("Martyn", e.g. `PRINT-TEST-QUEUE.md`, `SLICER-SETTINGS.md`): keep or neutralise (company's choice)

Git history and GitHub:
- [ ] 52 commits authored by `Claude <noreply@anthropic.com>` and 84 `Co-Authored-By: Claude` lines on `main` (count of 2026-12-07, extra audit, unchanged since 2026-12-06 (52 and 84); was 51 and 83 on 2026-12-02, 51 and 75 on 2026-11-29, 43 and 66 on 2026-11-22, 34 and 55 on 2026-11-19; re-count with step 1). The step 1 author grep also matches merge subjects naming `claude/…` branches (94 lines in all on 2026-12-06)
- [ ] Commit messages with vault or thesis references, e.g. 046fe49 "Name the vault decision codes in reference notes", f32681e "(rules carried over from msc-thesis)", 9ed8bb1 "Thesis plan §7: …", 1887328 "(D01 work order)", e15efe4 "assemblies per D01 path" (found 2026-11-22; dropped with a history rewrite or a fresh repository)
- [ ] PR history: PRs #1–#34 (count of 2026-12-07, no new PRs since 2026-12-02; #1–#26 on 2026-11-29, #1–#15 on 2026-11-22) came from `claude/…` and similar branches; PR titles and bodies stay on GitHub
- [ ] Before any history rewrite: regenerate the AI-assisted commit list (`Agent/Live/2026-11-24 AI-assisted commits.csv`) as evidence for the thesis AI register ([[2026-11-24 AI use register]])
- [ ] Decide: rewrite history (`git filter-repo` for authors and message lines) or hand over a fresh repository with one initial commit. A fresh repository drops both the history and the PR list

Local-only files on the Mac (never in Git, never in a zip of the folder):
- [ ] `CLAUDE.local.md`, `.claude/` (excluded via `.git/info/exclude`)

CAD and print files (not in Git while in development):
- [ ] `hardware/real-adapter/files/real-adapter-v9.f3d` and `real-adapter-v9.step` were tracked on `main` from b8ae783 (2026-11-16) until PR #12 removed them (merged 2026-11-19); they stay in the Git history, so the handover method must drop them. The step 1 grep reports "Binary file …real-adapter-v9.f3d matches" (compressed data, strings "D28" and "d05"; no real reference); since PR #12 the file is no longer in the tree, so the grep no longer reports it (2026-11-22)
- [ ] Export only the latest version of each part (STEP, plus STL if wanted); no earlier versions
- [ ] Licences: Unitree STEP/URDF derivatives (dummy, dummy shell) have no stated licence: internal use only, not shared; PICO controller scan (CC BY) needs the author credit; the Glock shell folder was removed on 2026-12-02 (Martyn: the sleeve is a new design, no part derives from the shell, so no CC BY credit is due; if the thesis mentions it as related work, cite it); the official PICO controller model in `hardware/pico-4-ultra-official/` is all rights reserved by PICO (SDK `LICENSE.md`): it is git-ignored and must stay out of the shared repo and the handover

## 3. Done

- 
