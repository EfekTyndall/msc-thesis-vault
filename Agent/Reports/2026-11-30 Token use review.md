---
date: 2026-11-30
tags: [agent, report]
---
# Token use review: what makes usage burn fast

Review only. Nothing was changed except this note. Every edit below needs Martyn's OK (two touch CLAUDE.md or the project instructions).

## Plain version

**Question and answer.** Usage burns fast mainly because a few threads grow very long. Every reply makes Claude re-read the whole thread so far, so cost is roughly (size of the thread) x (number of replies). The instructions, memory and CLAUDE.md files are not the main cause: they are about 10k tokens, a few percent of a long thread.

**One concrete case.** Thread "Redesign handheld rod layout" (Fusion work): 50 replies, 315k tokens of context at the end, 33.2M tokens re-read, $12.71. The thread "Close the day 2026-11-30": 1 reply, 125k tokens of context, 1.2M tokens re-read, $0.55. Same project files loaded in both; the difference is length. (Cost figures come from the session record, `get_session` usage fields; I treat them as the platform's estimate.)

**Why a new thread is not free either.** Even a one-reply thread ends at about 120k tokens of context (platform prompt, tools, our files, what it read). So 30 short threads cost about 30 x $0.55. The fix is not "more threads" or "fewer threads" but "short threads for short jobs, and a fresh thread when one grows long".

**What it means for the comparison.** Nothing for the thesis. These edits change how work is run, not what is measured.

**What it depends on.** Checked: the usage numbers below (7 of 128 threads sampled). Unverified: Opus counting more against your plan limit (the cost field shows similar price per token for Opus and Sonnet, so the limit weighting is unknown), image cost, weekly audit cost.

## Evidence: sampled threads (get_session usage)

| Thread | Model | Replies | End context | Tokens re-read | Cost |
|---|---|---|---|---|---|
| Redesign handheld rod layout | Opus (switched by Martyn) | 50 | 315k | 33.2M | $12.71 |
| Handheld Rethink | Opus, 1M window | 16 | 266k | 17.8M (+1.06M fresh input) | $9.36 |
| Sync Method: draft the test plan | Sonnet | 2 | 232k | 8.3M | $2.75 |
| Press Test: G8 buttons | Sonnet | 12 | 154k | 6.5M | $2.04 |
| Start the day 2026-11-30 | Sonnet | 6 | 134k | 3.1M | $1.34 |
| Merge recorder, rod and decision PRs | Sonnet | 2 | 123k | 1.9M | $0.61 |
| Close the day 2026-11-30 | Sonnet | 1 | 125k | 1.2M | $0.55 |

Two threads = $22.07 of $29.36 sampled (75%). Not sampled: the other 121 threads (thread list total 128 since 2026-11-09; two session records were not found).

## Candidate causes: confirmed or rejected

| Cause | Verdict | Evidence |
|---|---|---|
| Long threads (re-reading context every reply) | **Confirmed, main cause** | table above; auto-compaction only starts at 384k tokens, so threads run to 315k |
| Opus | **Partly confirmed** | the two costliest threads are Opus, but cost per re-read token is similar ($0.38 Opus vs $0.33 Sonnet per million, rough, includes writes and output); Opus hurts because those threads ran long, and plan-limit weighting is unverified |
| Many threads, each re-reading context | **Partly confirmed** | 128 threads in about 3 weeks, 11 on 2026-11-30; of 100 listed, about 29 lasted under 10 minutes and 25 were Start/Close the day; each costs about $0.55 floor |
| Deep research without asking | **Partly confirmed** | 14 of 26 Research notes are tagged "wide"; Handheld Rethink had 1.06M fresh input tokens against about 100 in every Sonnet thread, which fits heavy web fetching; cost of one run not isolated |
| Images (Fusion screenshots) | **Unverified** | 19 Fusion screenshots in project files, 100–280 KB each; images stay in context for the rest of the thread; no token count available |
| Long instructions and memory | **Rejected as main cause** | measured below: about 10k tokens always loaded, 3% of a 315k thread |
| Start-day / end-day skills | **Rejected** | Close the day $0.55, Start the day $1.34 |
| Weekly audit routine | **Unverified** | prompt 780 words + 227 words step 4b; runs weekly; routine usage not visible in session records |

## Always-loaded size (measured)

| Item | Words | Bytes | About tokens |
|---|---|---|---|
| msc-thesis/CLAUDE.md | 860 | 5,493 | 1.4k |
| msc-thesis-vault/CLAUDE.md | 1,085 | 6,981 | 1.7k |
| Project instructions (mirror) | 666 | 4,228 | 1.1k |
| Memory index MEMORY.md | 1,754 | 12,159 | 3.0k |
| Project files list in context (~185 lines) | | ~8,000 | ~2.0k |
| Total | | ~39 KB | ~9–10k |

Read on demand: Agent/Start here.md 1,610 words (~2.7k tokens); Waiting.md 3,349 words (~5k); Thesis draft gathering 5,182 words (~8k); thesis-plan 5,732 words. Memory folder: 77 files, 138 KB, only the index is always loaded plus a few recalled files per wake.

Duplication: the "research first / reference before building" paragraph (about 190 words) appears in both CLAUDE.md files and the project instructions; rules 1–7 of "How to work" are word-for-word the same in both CLAUDE.md files; 4 memory files (codes-need-names, reference-code-before-approach, research-before-options, research-first-rule) restate rules already in CLAUDE.md. Saving from removing duplicates: about 1.5k tokens per thread.

## Proposed edits, ranked by estimated saving

Estimated saving is a share of sampled spend; the first is reasoning from the table, not measured.

1. **Cap thread length (est. 30–50%).** Rule for threads: at about 20 replies or 150k tokens of context (read `used_tokens` with `get_session`, no id), write a 10-line handoff in the vault, tell Martyn, and continue in a fresh thread. Reason: halving the average context roughly halves the cost of a long thread. Where: project instructions bullet + project memory. Needs your OK.
2. **Opus only for the design step (est. 10–20%).** Fusion/CAD threads: reason with Opus, then switch back to Sonnet (`switch_model`) for slicing, print steps, PRs and notes. The rod thread's last steps were slicing and print instructions. Where: memory "Model routing" line + one line in the project instructions.
3. **Deep research asks first, once (est. 10–15%).** Replace "without asking first" in msc-thesis CLAUDE.md rule 10, vault CLAUDE.md rule 8 and the project instructions with: use bib + `Agent/Research/` first; if still not enough, name the question and ask once. Reverses your 2026-11-24 decision, so only on your yes. Needs your OK (CLAUDE.md).
4. **Fusion screenshots only to confirm a final state (est. 5–10%, unverified).** One screenshot per finished step, numeric reads otherwise. Where: memory Fusion line + project instructions.
5. **Short asks stay in chat, follow-ups go to a still-small thread (est. 5%).** The project instructions already say quick questions are answered in the conversation; add: follow-up to an open thread only if it is under ~100k tokens and under an hour old (the cache expires after 1 hour, and a cold 300k-token thread is re-written at full price). Merge/close threads of 1–2 replies are fine.
6. **Trim memory (est. 2%).** Index 12 KB to about 6 KB: merge the 18 day-close and station-jetson-check files into the newest one, delete the 4 rule files already in CLAUDE.md, drop finished items. Memory edits do not need CLAUDE.md approval, but I did not do it.
7. **Deduplicate CLAUDE.md (est. 1–2%).** Keep rules 1–7 and the research paragraph in msc-thesis/CLAUDE.md only; the vault CLAUDE.md points to them. Needs your OK (CLAUDE.md).
8. **Housekeeping (est. 1%).** Move the 19 Fusion screenshot PNGs and old CAD snapshots out of the project-files root so the listing in every thread is shorter; split `Start here.md` into a short top part (Live notes, folders) and the long per-step list.
9. **Open questions for later.** Lower the auto-compaction threshold (now 384k of 500k, set by the environment; I do not know if you can change it); measure the weekly audit cost; check whether PR auto-fix wake-ups re-read large threads.

Not recommended: shortening Start the day / Close the day, which cost $1.34 and $0.55.

## What is open

- Your yes or no per item above. Nothing is applied.
- Sample is 7 of 128 threads; the ranking may shift if the other threads differ.
