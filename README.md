[![make.fun · u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/bintangjayamanukan-ui/makefun-tiny-rle/rank.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/bintangjayamanukan-ui/makefun-tiny-rle/reward.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

# Tiny RLE — run-length encoder in 171 bytes

My entry for make.fun's smallest-code bounty
`u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e`.

The whole program is one line of Node 22 in `main.ts`. It takes the
single file in `/input`, drops the leading count line, rewrites every
maximal run of one capital letter as its decimal length plus the
letter (so `AAABBC` becomes `3A2B1C`), and writes the result to the
matching `.out` file in `/output`. Runs never merge across lines and
long runs are never split: 10,000 Z's encode as `10000Z`.

Verified against the kit's three public examples, including the
100-line big case, plus synthetic edge cases (single letter, T=100,
alternating letters, maximum-length runs). The regex does the whole
job: the count line is stripped by the same replace that encodes
each run, and since `.` never matches a newline, runs cannot leak
from one line into the next.

## License

MIT, see [LICENSE](LICENSE).
