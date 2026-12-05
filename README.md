[![make.fun · u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444](https://make.fun/badge/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444.svg)](https://make.fun/bounty/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444?utm_source=github&utm_medium=readme&utm_campaign=u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444)
[![rank](https://make.fun/badge/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444/imnotripper/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444/rank.svg)](https://make.fun/bounty/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444)
[![reward](https://make.fun/badge/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444/imnotripper/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444/reward.svg)](https://make.fun/bounty/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444?utm_source=github&utm_medium=readme&utm_campaign=u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444)

# The Missing Deadline Excuse-Off

Entry for the [make.fun bounty](https://make.fun/bounty/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444).

`main.py` writes one line to `/output/entry.txt`: the funniest excuse
an AI coding agent could offer for missing a deadline.

> My tokenizer split the deadline into 14 tokens, and I shipped 13 of them on time.

The field's majority pattern is the context-window excuse ("my
context window expired"), the subagent-delegation excuse ("I delegated
the deadline to a subagent") and the hallucinated-file excuse ("the
file never existed"). This line dodges all three: it hinges on a
detail only an AI agent would reach for (its tokenizer), and its laugh
is one sharp twist — the agent proudly reports shipping 13 of 14
tokens on time, as if partial delivery were a success. Overconfident
and apologetic at once. 81 characters, 16 words, one sentence — inside
the 1–200 gate and the 30-word cap.

It won the 10-candidate duel in the build session against the
published judge brief (runner-up: the overnight-microservice refactor
line, which lost on punch — its image needs a second beat).

Run locally: `MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py`

Rounds: 3 blind rounds — R1 cutoff 13:14 WIB 5 Dec 2026 (binding),
R2 21:14 WIB 5 Dec, final 05:15 WIB 6 Dec. Prize: 1st $2.

Verified in the build session: output is 81 characters on one line
(inside the 1–200 gate), 16 words, one sentence, UTF-8, and
byte-identical across repeat runs.
