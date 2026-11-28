# ARC Prize 2026: a writeup

My entries to both ARC Prize 2026 tracks on Kaggle: the static ARC-AGI-2 puzzles and the interactive ARC-AGI-3 games. The
competition closed on 2 November 2026 (23:59 UTC). I did not reach a medal. This page records what I submitted, how it
scored, what worked, and what did not.

The design notes behind both entries are written up in a series of design notes on
[rohitravi.com](https://www.rohitravi.com/posts/arc-prize-2026/) and on the
[project page](https://www.rohitravi.com/projects/arc-prize-2026/).

## Results

Public leaderboard only. The public board scores a sample of the tasks; the final standing is decided on a private split
that I have not recorded, so **my final private rank and score are unknown to me and are not stated here.**

| Track | Best public score | Public rank (board of 2 Nov 2026, 00:00 UTC) | Context on that board |
|---|---|---|---|
| ARC-AGI-2 (static puzzles) | 31.11 (224 / 720) | 855 / 3,589 | bronze line 32.22 at rank 358; silver 33.19 at rank 179 |
| ARC-AGI-3 (interactive games) | 30.96 | 670 / 5,037 | silver lines about 32.8; bronze about 31.57 |

Where I started matters. An older ARC-AGI-2 baseline of mine scored 30.14, which is the stock public-notebook score (196 teams sit
on exactly that number), and the first ARC-AGI-3 submission (22.38) was an adopted public notebook. Everything above that
came from my own changes.

## Static track (ARC-AGI-2)

**Approach.** A test-time-trained four-billion-parameter language model (a Qwen3-4B fork of the public pipeline) proposes
candidate outputs, with a candidate-pool decomposition, and a sandboxed program verifier checks and selects. The idea was that
the model gives coverage and the deterministic layer gives truth.

**What worked.** An eight-view rescoring pass gave my best score (31.11); a second seed of the same recipe returned 30.97.

**What did not work.**
- Sixteen-view rescoring was worse (29.03 against 31.11), so more views were not simply better.
- Across three official draws of the same lineage the scores were 31.11, 30.97 and 29.03, an SD of about 1.2 points. My
  paired calibration put my expected true score near 31.9, well short of the silver-safe line (about 33.5), so I followed a
  pre-written rule to stop rather than spend a slot on a long shot.
- The GPU quota ran out before a planned red-team check could run.

## Interactive track (ARC-AGI-3)

**Approach.** A fork of the public Milestone-2 harness: a language-model policy wrapped in deterministic guards (no-op,
stale-state, batch and reset guards), a priority scheduler derived from the official score function, and a solved-level
memory that is re-injected every turn.

**What worked.** The memory version took the public score from 22.38 to **30.96** (+8.58), the best real gain of the project.

**What did not work.** My final public score stayed under the bronze line (31.57 on the 2 Nov board).

## Lessons

1. The public notebooks set a high floor, and the gap between the floor and a medal was a few tasks, which was within the
   noise of my own seeds. I could not tell a real improvement from a lucky draw with the one submission a day.
2. Pre-registering predictions and a stop rule kept me from burning submissions, but it also meant I stopped short of
   gambling on the last days.
3. A layered design (probabilistic proposer, deterministic verifier and memory) worked best on the interactive track, where
   memory carried a solved level's rule forward.

## What is in this repository

Only this writeup. The competition data and the public notebooks I started from belong to their owners and are not
redistributed. My code and logs are in private working directories.
