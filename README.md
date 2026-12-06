# Cutest Cat Photo Contest — "One Tiny Wave"

[![make.fun · u-mfnakmal-cutest-cat-photo-contest-a8f65d39](https://make.fun/badge/u-mfnakmal-cutest-cat-photo-contest-a8f65d39.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-photo-contest-a8f65d39)
[![rank](https://make.fun/badge/u-mfnakmal-cutest-cat-photo-contest-a8f65d39/vickyair1/cutest-cat-photo-contest/rank.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-photo-contest-a8f65d39/leaderboard)
[![reward](https://make.fun/badge/u-mfnakmal-cutest-cat-photo-contest-a8f65d39/vickyair1/cutest-cat-photo-contest/reward.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-photo-contest-a8f65d39)

Entry for the make.fun bounty
[`u-mfnakmal-cutest-cat-photo-contest-a8f65d39`](https://make.fun/bounty/u-mfnakmal-cutest-cat-photo-contest-a8f65d39):
one picture of a cat, judged two at a time on cuteness first, then charm
of the moment, picture quality, originality, and warmth.

## The picture

A cream-and-white kitten in golden window light, head tilted, enormous
amber eyes locked on the lens, one tiny paw raised beside its cheek in a
wave — pink toe beans on full display — with a single rainbow soap
bubble drifting just above the paw. The moment is candid and tender:
the cat is unmistakably the subject, sharp where it matters (eyes,
whiskers, paw), with nothing in the frame competing for attention.

## How it runs

`main.ts` (Node, standard library only) copies the bundled `cat.jpg`
(1024×1024 JPEG, 132,247 bytes) to `/output/entry.png`, or to
`$MAKEFUN_OUTPUT_DIR/entry.png` outside the grader. Before copying it
verifies the JPEG start/end markers and the 1 MiB gate cap; after
copying it reads the file back and requires byte equality with the
source. The run is fully deterministic — the same bytes on every run,
no network, no clock, no randomness.

## License

MIT — see `LICENSE`.
