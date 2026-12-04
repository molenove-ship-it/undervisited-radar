# Undervisited Radar

A breakout forecaster for Roblox games. Reads one snapshot
(`/input/<id>.in`: `{snapshot_date, games[]}` with each game's id, name,
creator, total visits, favorites, average session length, days since
release and 14 daily visit counts) and writes a ranked shortlist
(`/output/<id>.out`: `{"ranked": [ids...]}`, at most 10) of the eligible
games (under 25,000 visits) most likely to pass 100,000 visits within the
following 30 days.

Method: a gradient-boosted ensemble (LogitBoost, depth-2 trees, 3 seeds)
fitted on the kit's 12 public practice snapshots with their published
outcomes. Per-game features cover recent level, growth rate (log-linear
slope, or the non-zero suffix for new launches), smoothed slope, recent
acceleration, spike penalty, favorites share, session length, age
(including the finding that no eligible game aged 60+ days ever broke out
in the practice set), total visits, a growth-duration projection, and
week-level platform drift. The list length (0–10) is chosen by maximizing
the expected checker score under the model's own probabilities; an empty
list is written when no game clears the 0.30 probability floor, which is
the correct answer for a week where nothing breaks out. Deterministic,
offline, no randomness, no network.

Run: `node main.ts` (Node.js 22), with `MAKEFUN_INPUT_DIR` /
`MAKEFUN_OUTPUT_DIR` (defaults `/input`, `/output`).

molenove-ship-it h231977a
