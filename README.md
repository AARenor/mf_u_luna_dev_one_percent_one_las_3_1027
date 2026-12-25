# One Last Line

A small Python 3.13 entrypoint for the make.fun bounty. It uses only the standard library and performs no network access.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the destination directory and writes `entry.txt` there, so this command produces `out/entry.txt`. `MAKEFUN_OUTPUT_DIR` takes precedence; when it is unset, `OUTPUT_DIR` is used, and when neither is set the destination is `/output`.

The output is the selected sentence encoded as UTF-8, with no trailing newline. The character count is printed to stderr.

## Badges

[![make.fun · u-luna-dev-one-percent-one-last-line-5ede3de4](https://make.fun/badge/u-luna-dev-one-percent-one-last-line-5ede3de4.svg)](https://make.fun/bounty/u-luna-dev-one-percent-one-last-line-5ede3de4)
[![rank](https://make.fun/badge/u-luna-dev-one-percent-one-last-line-5ede3de4/AARenor/mf_u_luna_dev_one_percent_one_las_3_1027/rank.svg)](https://make.fun/bounty/u-luna-dev-one-percent-one-last-line-5ede3de4/leaderboard)
[![reward](https://make.fun/badge/u-luna-dev-one-percent-one-last-line-5ede3de4/AARenor/mf_u_luna_dev_one_percent_one_las_3_1027/reward.svg)](https://make.fun/bounty/u-luna-dev-one-percent-one-last-line-5ede3de4)
