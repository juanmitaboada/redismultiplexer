# Bench baseline

Reference numbers for redismultiplexer 1.0.7, measured with
`bench/rmbench.py` before any performance work. Later versions are compared
against them with `rmbench.py compare`.

The table across every published version, measured together, is the last
section, "Across versions".

## Environment

| Item | Value |
|---|---|
| CPU | 12th Gen Intel Core i7-1250U, 12 logical CPUs, 30 GiB RAM |
| OS | Ubuntu 26.04.1 LTS, kernel 7.0.0-42-generic |
| Redis | 8.0.5, local, 127.0.0.1:6390, no persistence |
| Binary | 1.0.7 program code, `cargo build --locked --release`, rustc 1.99.1 |
| Harness | Python 3.14.4 |
| Date | 2026-11-10 |

## How it was measured

```sh
python3 bench/rmbench.py run --tag quick --repeat 3 --label rust-1.0.7 \
    --cmd 'target/release/redismultiplexer {config}' \
    --redis redis://127.0.0.1:6390 --results ~/rmbench/1.0.7
python3 bench/rmbench.py run --tag full --label rust-1.0.7 \
    --cmd 'target/release/redismultiplexer {config}' \
    --redis redis://127.0.0.1:6390 --results ~/rmbench/1.0.7
```

Every run ended `ok` with 0 missing packages.

## quick (median of 3)

| scenario | status | msg/s | MiB/s | drain s | stop s | missing | cpu user s | cpu sys s | max RSS MiB |
|---|---|---|---|---|---|---|---|---|---|
| q_base.c1 | ok | 914 | 0.17 | 5.47 | 2.57 | 0 | 0.14 | 0.27 | 6.2 |
| q_base.c2 | ok | 1824 | 0.35 | 2.74 | 3.27 | 0 | 0.11 | 0.21 | 6.4 |
| q_base.c8 | ok | 2935 | 0.56 | 1.70 | 3.34 | 0 | 0.11 | 0.20 | 6.9 |
| q_fanout | ok | 1826 | 0.35 | 2.74 | 3.28 | 0 | 0.12 | 0.19 | 6.4 |
| q_limits | ok | 1834 | 0.35 | 2.73 | 3.29 | 0 | 0.10 | 0.20 | 6.4 |
| q_payload4k | ok | 1825 | 7.13 | 2.74 | 3.28 | 0 | 0.13 | 0.20 | 6.4 |
| q_ordering | ok | 1031 | 0.20 | 4.85 | 3.16 | 0 | 0.15 | 0.23 | 8.1 |
| q_filter.froot | ok | 1810 | 0.17 | 2.76 | 3.27 | 0 | 0.16 | 0.17 | 7.0 |
| q_filter.fclient | ok | 1830 | 0.17 | 2.73 | 3.28 | 0 | 0.15 | 0.20 | 7.1 |
| q_mixed_plain.i0 | ok | 1851 | 0.35 | 2.70 | 3.30 | 0 | 0.10 | 0.18 | 6.3 |
| q_mixed_plain.i1 | ok | 1848 | 0.35 | 2.71 | 4.00 | 0 | 0.13 | 0.24 | 6.3 |
| q_mixed_plain.i2 | ok | 1852 | 0.35 | 2.70 | 4.00 | 0 | 0.16 | 0.30 | 6.5 |
| q_mixed_plain | ok | 5533 | 1.05 | 2.71 | 4.01 | 0 | 0.40 | 0.72 | 6.5 |
| q_mixed.i0 | ok | 1855 | 0.35 | 2.69 | 3.23 | 0 | 0.10 | 0.22 | 6.4 |
| q_mixed.i1 | ok | 1854 | 0.35 | 2.70 | 4.00 | 0 | 0.14 | 0.24 | 6.3 |
| q_mixed.i2 | ok | 1044 | 0.20 | 4.79 | 4.00 | 0 | 0.16 | 0.32 | 8.3 |
| q_mixed.i3 | ok | 1855 | 0.18 | 2.70 | 4.01 | 0 | 0.32 | 0.31 | 7.0 |
| q_mixed | ok | 4175 | 0.70 | 4.79 | 4.01 | 0 | 0.71 | 1.10 | 8.3 |

## full

| scenario | status | msg/s | MiB/s | drain s | stop s | missing | cpu user s | cpu sys s | max RSS MiB |
|---|---|---|---|---|---|---|---|---|---|
| payload.p64.c1 | ok | 916 | 0.06 | 21.84 | 3.18 | 0 | 0.52 | 0.96 | 6.4 |
| payload.p64.c2 | ok | 1839 | 0.11 | 10.87 | 3.14 | 0 | 0.38 | 0.71 | 6.3 |
| payload.p64.c4 | ok | 3095 | 0.19 | 6.46 | 3.57 | 0 | 0.39 | 0.77 | 6.7 |
| payload.p64.c8 | ok | 5334 | 0.33 | 3.75 | 3.29 | 0 | 0.33 | 0.58 | 7.1 |
| payload.p200.c1 | ok | 919 | 0.17 | 21.77 | 3.25 | 0 | 0.48 | 1.00 | 6.3 |
| payload.p200.c2 | ok | 1834 | 0.35 | 10.90 | 3.12 | 0 | 0.38 | 0.62 | 6.4 |
| payload.p200.c4 | ok | 3685 | 0.70 | 5.43 | 2.59 | 0 | 0.37 | 0.57 | 6.7 |
| payload.p200.c8 | ok | 7294 | 1.39 | 2.74 | 3.29 | 0 | 0.29 | 0.63 | 7.1 |
| payload.p4096.c1 | ok | 914 | 3.57 | 21.89 | 3.14 | 0 | 0.59 | 0.96 | 6.3 |
| payload.p4096.c2 | ok | 1835 | 7.17 | 10.90 | 3.12 | 0 | 0.40 | 0.68 | 6.5 |
| payload.p4096.c4 | ok | 3670 | 14.34 | 5.45 | 2.58 | 0 | 0.42 | 0.67 | 6.8 |
| payload.p4096.c8 | ok | 7260 | 28.36 | 2.75 | 3.28 | 0 | 0.35 | 0.58 | 7.2 |
| payload64k.c1 | ok | 910 | 56.89 | 2.20 | 2.82 | 0 | 0.16 | 0.17 | 6.5 |
| payload64k.c2 | ok | 1825 | 114.06 | 1.10 | 2.92 | 0 | 0.13 | 0.17 | 7.4 |
| payload64k.c4 | ok | 1270 | 79.34 | 1.57 | 3.45 | 0 | 0.17 | 0.17 | 8.1 |
| payload64k.c8 | ok | 1547 | 96.71 | 1.29 | 2.74 | 0 | 0.24 | 0.21 | 10.4 |
| fanout.c1.mreplicant.n1 | ok | 919 | 0.17 | 21.76 | 3.27 | 0 | 0.50 | 0.94 | 6.4 |
| fanout.c1.mreplicant.n3 | ok | 917 | 0.53 | 21.80 | 3.23 | 0 | 0.60 | 1.22 | 6.5 |
| fanout.c1.mspreader.n1 | ok | 921 | 0.18 | 21.72 | 3.30 | 0 | 0.50 | 0.88 | 6.3 |
| fanout.c1.mspreader.n3 | ok | 914 | 0.17 | 21.87 | 3.15 | 0 | 0.52 | 0.93 | 6.4 |
| fanout.c4.mreplicant.n1 | ok | 3103 | 0.59 | 6.45 | 2.57 | 0 | 0.30 | 0.58 | 6.5 |
| fanout.c4.mreplicant.n3 | ok | 3670 | 2.10 | 5.45 | 2.57 | 0 | 0.50 | 1.04 | 6.8 |
| fanout.c4.mspreader.n1 | ok | 3106 | 0.59 | 6.44 | 2.58 | 0 | 0.30 | 0.60 | 6.6 |
| fanout.c4.mspreader.n3 | ok | 3099 | 0.59 | 6.45 | 2.56 | 0 | 0.33 | 0.60 | 6.7 |
| fanout.c8.mreplicant.n1 | ok | 5357 | 1.02 | 3.73 | 3.30 | 0 | 0.33 | 0.79 | 7.0 |
| fanout.c8.mreplicant.n3 | ok | 5309 | 3.04 | 3.77 | 3.28 | 0 | 0.48 | 1.12 | 7.5 |
| fanout.c8.mspreader.n1 | ok | 5324 | 1.02 | 3.76 | 3.28 | 0 | 0.27 | 0.57 | 6.9 |
| fanout.c8.mspreader.n3 | ok | 5343 | 1.02 | 3.74 | 3.29 | 0 | 0.29 | 0.56 | 7.0 |
| limits.n1 | ok | 1847 | 0.35 | 10.83 | 3.18 | 0 | 0.36 | 0.73 | 6.6 |
| limits.n3 | ok | 1843 | 1.05 | 10.85 | 3.17 | 0 | 0.48 | 1.12 | 6.5 |
| limits_time | ok | 1838 | 0.35 | 10.88 | 3.14 | 0 | 0.43 | 0.84 | 6.5 |
| ordering.c1 | ok | 825 | 0.16 | 24.24 | 2.78 | 0 | 0.56 | 0.97 | 7.8 |
| ordering.c2 | ok | 1502 | 0.29 | 13.32 | 2.70 | 0 | 0.44 | 0.72 | 8.8 |
| ordering.c8 | ok | 4060 | 0.77 | 4.93 | 3.10 | 0 | 0.36 | 0.63 | 12.1 |
| filter.c1.froot | ok | 919 | 0.09 | 21.77 | 3.26 | 0 | 0.76 | 0.80 | 6.9 |
| filter.c1.fclient | ok | 915 | 0.09 | 21.86 | 3.16 | 0 | 0.84 | 0.79 | 7.0 |
| filter.c2.froot | ok | 1828 | 0.17 | 10.94 | 3.08 | 0 | 0.64 | 0.63 | 7.2 |
| filter.c2.fclient | ok | 1846 | 0.18 | 10.84 | 3.18 | 0 | 0.68 | 0.57 | 7.2 |
| filter.c8.froot | ok | 7321 | 0.70 | 2.73 | 3.30 | 0 | 0.55 | 0.43 | 7.9 |
| filter.c8.fclient | ok | 7336 | 0.70 | 2.73 | 3.31 | 0 | 0.64 | 0.46 | 8.2 |
| mixed_plain.i0 | ok | 1856 | 0.35 | 10.78 | 3.24 | 0 | 0.31 | 0.65 | 6.4 |
| mixed_plain.i1 | ok | 1857 | 0.35 | 10.77 | 4.01 | 0 | 0.39 | 0.69 | 6.5 |
| mixed_plain.i2 | ok | 1856 | 0.35 | 10.78 | 4.01 | 0 | 0.43 | 0.77 | 6.4 |
| mixed_plain | ok | 5566 | 1.06 | 10.78 | 4.01 | 0 | 1.13 | 2.11 | 6.5 |
| mixed.i0 | ok | 1859 | 0.35 | 10.76 | 3.85 | 0 | 0.35 | 0.67 | 6.4 |
| mixed.i1 | ok | 1861 | 0.35 | 10.75 | 3.98 | 0 | 0.36 | 0.70 | 6.5 |
| mixed.i2 | ok | 1517 | 0.29 | 13.18 | 3.00 | 0 | 0.41 | 0.67 | 8.5 |
| mixed.i3 | ok | 1861 | 0.18 | 10.74 | 4.01 | 0 | 0.72 | 0.65 | 7.1 |
| mixed | ok | 6068 | 1.01 | 13.18 | 4.01 | 0 | 1.85 | 2.69 | 8.5 |

## Notes

- 1.0.7 is capped at about 915 msg/s per worker thread (the ordering queuer
  polls with a 1 ms sleep), whatever the payload, mode or number of clients;
  throughput grows roughly linearly with `children`.
- `q_base.c8` (5000 packages) is dominated by start-up; use
  `payload.p200.c8` for the 8-children figure. `payload64k` uses 2000
  packages, so its 4 and 8 children runs are too short to trust.
- Stop time after SIGINT is 2.6-4.0 s (fixed sleeps in the shutdown path); it
  is not part of the throughput figures. Peak RSS is 6-12 MiB.
- The harness used about 1.2 % of one CPU while the runs were draining.
- A first quick pass overlapped other work on the laptop and was discarded;
  the table above is the repeated pass (within 1-2 % of the first).

# 1.0.8

Release 1.0.8: the queuer waits on its channel instead of polling every
millisecond, and each worker reads its own queuer replies. 1.0.7 and 1.0.8
were measured on the same day, on the same machine, with the same harness
(the one that adds the time-boxed `fast` tier), so the tables below compare
like with like. The 1.0.7 tables above were taken with the earlier harness and
counts and stay as they were.

## Environment

As for 1.0.7 above (same laptop, OS, kernel, Redis 8.0.5 on 127.0.0.1:6390,
rustc 1.99.1, Python 3.14.4). Binaries: 1.0.7 from commit 76deefc and 1.0.8
from the `release: 1.0.8` commit, both `cargo build --locked --release`.
The later commit `fix: read the stop order before answering a queuer request`
only moves the queuer's read of its stop order ahead of each answer, with the
same work per request, so it does not change the path measured here.
Date: 2026-11-10.

## How it was measured

```sh
# fast: time-boxed, 5 s per run, about 2 min per build for 3 repetitions
python3 bench/rmbench.py run --tag fast --repeat 3 --label rust-1.0.8 \
    --cmd 'target/release/redismultiplexer {config}' \
    --redis redis://127.0.0.1:6390 --results ~/rmbench/fast/1.0.8
# deep: quick matrix with 30 times the counts (150000 packages per source),
# 49 min for 1.0.7 and 5 min for 1.0.8
python3 bench/rmbench.py run --tag quick --repeat 3 --scale 30 \
    --max-bytes 2147483648 --timeout 600 --label rust-1.0.8 \
    --cmd 'target/release/redismultiplexer {config}' \
    --redis redis://127.0.0.1:6390 --results ~/rmbench/deep/1.0.8
# q_base.c8 again at --scale 60: at scale 30 1.0.8 drains it in 1.6 s
python3 bench/rmbench.py run --scenario q_base.c8 --repeat 3 --scale 60 \
    --max-bytes 2147483648 --timeout 600 --label rust-1.0.8 \
    --cmd 'target/release/redismultiplexer {config}' \
    --redis redis://127.0.0.1:6390 --results ~/rmbench/deep-c8/1.0.8
```

The same commands with `--label rust-1.0.7` and the 1.0.7 binary give the
1.0.7 columns. Every run of both builds ended `ok` with 0 missing packages
(none of these runs stops a busy source with ordering and one child, the case
that fix is about).

## fast (median of 3, msg/s)

| scenario | rust-1.0.7 msg/s | rust-1.0.8 msg/s | ratio rust-1.0.8/rust-1.0.7 | rust-1.0.7 missing | rust-1.0.8 missing |
|---|---|---|---|---|---|
| fast.c1 | 918 | 29557 | 32.20 | 0 | 0 |
| fast.c2 | 1836 | 38264 | 20.84 | 0 | 0 |
| fast.c8 | 7333 | 86405 | 11.78 | 0 | 0 |
| fast_fanout | 1844 | 38292 | 20.76 | 0 | 0 |
| fast_ordering | 1776 | 39722 | 22.36 | 0 | 0 |

1.0.8 detail:

| scenario | status | msg/s | MiB/s | drain s | stop s | missing | cpu user s | cpu sys s | max RSS MiB |
|---|---|---|---|---|---|---|---|---|---|
| fast.c1 | ok | 29557 | 5.64 | 5.01 | 3.02 | 0 | 1.04 | 2.37 | 7.0 |
| fast.c2 | ok | 38264 | 7.30 | 5.01 | 3.01 | 0 | 2.06 | 4.31 | 7.2 |
| fast.c8 | ok | 86405 | 16.48 | 5.01 | 2.02 | 0 | 4.65 | 9.45 | 9.2 |
| fast_fanout | ok | 38292 | 7.30 | 5.00 | 2.03 | 0 | 1.78 | 3.64 | 7.4 |
| fast_ordering | ok | 39722 | 5.60 | 5.00 | 3.02 | 0 | 2.13 | 3.75 | 40.1 |

## deep: quick at scale 30 (median of 3, msg/s)

| scenario | rust-1.0.7 msg/s | rust-1.0.8 msg/s | ratio rust-1.0.8/rust-1.0.7 | rust-1.0.7 missing | rust-1.0.8 missing |
|---|---|---|---|---|---|
| q_base.c1 | 922 | 30295 | 32.86 | 0 | 0 |
| q_base.c2 | 1838 | 38316 | 20.84 | 0 | 0 |
| q_base.c8 (scale 60) | 7150 | 91165 | 12.75 | 0 | 0 |
| q_fanout | 1831 | 38642 | 21.10 | 0 | 0 |
| q_limits | 1833 | 38887 | 21.21 | 0 | 0 |
| q_payload4k | 1836 | 32604 | 17.76 | 0 | 0 |
| q_ordering | 1727 | 29590 | 17.13 | 0 | 0 |
| q_filter.froot | 1834 | 40920 | 22.31 | 0 | 0 |
| q_filter.fclient | 1832 | 38926 | 21.24 | 0 | 0 |
| q_mixed_plain.i0 | 1854 | 28994 | 15.63 | 0 | 0 |
| q_mixed_plain.i1 | 1856 | 28658 | 15.44 | 0 | 0 |
| q_mixed_plain.i2 | 1855 | 28440 | 15.33 | 0 | 0 |
| q_mixed_plain | 5562 | 85306 | 15.34 | 0 | 0 |
| q_mixed.i0 | 1859 | 23906 | 12.86 | 0 | 0 |
| q_mixed.i1 | 1860 | 23909 | 12.86 | 0 | 0 |
| q_mixed.i2 | 1752 | 17972 | 10.26 | 0 | 0 |
| q_mixed.i3 | 1860 | 26349 | 14.17 | 0 | 0 |
| q_mixed | 7009 | 71882 | 10.26 | 0 | 0 |

1.0.8 detail:

| scenario | status | msg/s | MiB/s | drain s | stop s | missing | cpu user s | cpu sys s | max RSS MiB |
|---|---|---|---|---|---|---|---|---|---|
| q_base.c1 | ok | 30295 | 5.78 | 4.95 | 3.06 | 0 | 0.88 | 1.94 | 6.8 |
| q_base.c2 | ok | 38316 | 7.31 | 3.92 | 3.11 | 0 | 1.36 | 2.84 | 7.2 |
| q_base.c8 (scale 60) | ok | 91165 | 17.39 | 3.29 | 2.74 | 0 | 3.13 | 6.33 | 9.5 |
| q_fanout | ok | 38642 | 7.37 | 3.88 | 3.14 | 0 | 1.38 | 2.82 | 7.3 |
| q_limits | ok | 38887 | 7.42 | 3.86 | 3.16 | 0 | 1.38 | 2.81 | 7.3 |
| q_payload4k | ok | 32604 | 127.36 | 4.60 | 3.42 | 0 | 1.79 | 3.12 | 7.2 |
| q_ordering | ok | 29590 | 5.64 | 5.07 | 3.88 | 0 | 1.59 | 2.85 | 40.1 |
| q_filter.froot | ok | 40920 | 3.90 | 3.67 | 3.37 | 0 | 2.16 | 2.30 | 7.9 |
| q_filter.fclient | ok | 38926 | 3.71 | 3.85 | 3.16 | 0 | 2.53 | 2.34 | 8.0 |
| q_mixed_plain.i0 | ok | 28994 | 5.53 | 5.17 | 2.87 | 0 | 1.57 | 3.25 | 7.1 |
| q_mixed_plain.i1 | ok | 28658 | 5.47 | 5.23 | 3.01 | 0 | 1.54 | 3.25 | 7.0 |
| q_mixed_plain.i2 | ok | 28440 | 5.42 | 5.27 | 3.02 | 0 | 1.64 | 3.38 | 6.8 |
| q_mixed_plain | ok | 85306 | 16.27 | 5.28 | 3.02 | 0 | 4.75 | 9.93 | 7.1 |
| q_mixed.i0 | ok | 23906 | 4.56 | 6.28 | 2.67 | 0 | 1.73 | 3.49 | 6.8 |
| q_mixed.i1 | ok | 23909 | 4.56 | 6.27 | 3.01 | 0 | 1.83 | 3.50 | 6.9 |
| q_mixed.i2 | ok | 17972 | 3.43 | 8.35 | 3.00 | 0 | 2.00 | 3.54 | 31.3 |
| q_mixed.i3 | ok | 26349 | 2.51 | 5.69 | 4.01 | 0 | 2.80 | 3.02 | 7.6 |
| q_mixed | ok | 71882 | 12.00 | 8.35 | 4.01 | 0 | 8.36 | 13.62 | 31.3 |

## Notes on 1.0.8

- The per-worker cap of 1.0.7 (about 915 msg/s) is gone: one worker now
  moves about 30000 msg/s, two about 38000, eight about 91000 on this
  laptop. Without ordering each package still makes two channel hops through
  the single queuer thread and one round trip per BLPOP and per RPUSH, which
  is what limits it now.
- The fast tier and the deep run agree within about 5 % except for ordering
  (39722 against 29590): a drain run ends only after the 1 s ordering buffer
  has released its last packages, while the time box counts what was taken
  from the source. The fast tier is enough to tell whether a change helps;
  the deep run is the reference.
- A second fast pass, started by mistake 20 minutes after the first, gave the
  same 1.0.7 numbers (within 1 %) and 1.0.8 numbers 5-12 % lower; the first
  pass, run on an idle laptop, is the one in the table.
- 1.0.8 uses about 40 MiB peak RSS with ordering at this rate (the 1 s
  ordering buffer holds about 40000 packages); 7-9 MiB otherwise.
- Stop time after SIGINT is still 2-4 s (fixed sleeps in the shutdown path).

# 1.1.0

Release 1.1.0: no queuer (each child delivers its own packages without
ordering; one sender delivers ordered packages for every child, pipelined),
packages as bytes, filters compiled once, per-target failure handling,
a logger that writes each line in one call. 1.0.8 and 1.1.0 were measured on the
same day, on the same machine, with the same harness, interleaved; the 1.0.7
and 1.0.8 tables above stay as they were.

## Environment

As for 1.0.7 above (same laptop, Redis 8.0.5 on 127.0.0.1:6390 without
persistence), rustc 1.99.1. Binaries: 1.0.8 from the tag v1.0.8 (b5f2b11) and
1.1.0 from the `release: 1.1.0` commit, both `cargo build --locked --release`;
for the last table also main before 1.1.0 (0a38bbf, the 1.1.0 code without the
last two stages). The program was pinned to cores 0-3 and the harness (with the
delay proxy and the feeder of `fast_ordering_remote`) to cores 4-11, the
machine otherwise idle. Date: 2026-11-17.

## How it was measured

The builds were run in turns, the first build of each round alternating, with a
check before every run that no other client was connected to the Redis:

```sh
# one run; <selection> as below, <build> 1.0.8 or 1.1.0
taskset -c 4-11 python3 bench/rmbench.py run <selection> --label rust-<build> \
    --cmd 'taskset -c 0-3 <binary> {config}' \
    --redis redis://127.0.0.1:6390 --results <dir>
# fast: --tag fast, 5 rounds
# deep: --tag quick --scale 30 --max-bytes 2147483648 --timeout 600, 3 rounds
# q_base.c8: --scenario q_base.c8 --scale 60 (same limits), 3 rounds
# full: --tag full, 3 rounds
# fast.c1 against main: --scenario fast.c1, 10 rounds, three builds
```

Every run of every build ended `ok` with 0 missing packages (58 runs). With
ordering the msg/s columns count the packages delivered to the targets in the
time box (the harness has counted that way since `fast_ordering_remote` was
added); the ordering figures of the 1.0.7 and 1.0.8 sections above counted the
packages popped from the source. CPU per package is the program's user plus
system time over the packages delivered. `fast_ordering_remote` is fed at 6000
packages per second to a target 1 ms away; 1.1.0 keeps up with the feed and
drains before the time box ends, so its figure is a lower bound.

## fast (median of 5, range in brackets)

| scenario | 1.0.8 msg/s | 1.1.0 msg/s | 1.1.0/1.0.8 | CPU us/pkg 1.0.8 | CPU us/pkg 1.1.0 | missing (worst) |
|---|---|---|---|---|---|---|
| fast.c1 | 32286 (30849-33533) | 44260 (40918-46701) | 1.37 | 17.1 | 11.9 | 0 |
| fast.c2 | 56121 (54749-58518) | 75170 (73113-75758) | 1.34 | 22.2 | 15.0 | 0 |
| fast.c8 | 68839 (67277-70160) | 85963 (80250-87211) | 1.25 | 24.6 | 14.4 | 0 |
| fast_fanout | 55984 (55193-57576) | 72374 (66456-75140) | 1.29 | 22.1 | 15.4 | 0 |
| fast_ordering | 45517 (43260-45732) | 85944 (81620-87870) | 1.89 | 22.1 | 10.9 | 0 |
| fast_filter | 57736 (56396-58888) | 93924 (90622-95477) | 1.63 | 45.8 | 23.0 | 0 |
| fast_limits | 55576 (54624-56266) | 71925 (71027-73059) | 1.29 | 22.2 | 15.4 | 0 |
| fast_ordering_remote | 1554 (971-1584) | 6004 (5992-6012) | 3.86 | 64.4 | 15.2 | 0 |

## deep: quick at scale 30 (median of 3, range in brackets)

| scenario | 1.0.8 msg/s | 1.1.0 msg/s | 1.1.0/1.0.8 | CPU us/pkg 1.0.8 | CPU us/pkg 1.1.0 | missing (worst) |
|---|---|---|---|---|---|---|
| q_base.c1 | 33700 (31891-33702) | 42594 (40825-43354) | 1.26 | 17.8 | 11.6 | 0 |
| q_base.c2 | 56387 (56016-58350) | 77549 (74817-78018) | 1.38 | 22.0 | 14.4 | 0 |
| q_base.c8 | 70793 (70068-72049) | 82943 (82454-83164) | 1.17 | 24.4 | 14.9 | 0 |
| q_fanout | 56926 (55945-57109) | 76478 (76310-77038) | 1.34 | 21.6 | 14.6 | 0 |
| q_limits | 57275 (57008-57381) | 76310 (73247-76722) | 1.33 | 21.6 | 14.5 | 0 |
| q_payload4k | 51092 (50630-52674) | 67509 (56607-70044) | 1.32 | 23.0 | 16.0 | 0 |
| q_ordering | 35457 (34710-36129) | 70420 (69422-71398) | 1.99 | 20.9 | 11.9 | 0 |
| q_filter.froot | 60865 (60460-61160) | 97209 (87904-98464) | 1.60 | 43.9 | 22.0 | 0 |
| q_filter.fclient | 55908 (55044-56860) | 97792 (95283-97984) | 1.75 | 48.5 | 21.8 | 0 |
| q_mixed_plain.i0 | 23246 (22943-23800) | 29956 (27902-30239) | 1.29 | 25.7 | 14.4 | 0 |
| q_mixed_plain.i1 | 23249 (22485-23802) | 29368 (29237-30496) | 1.26 | 26.1 | 14.5 | 0 |
| q_mixed_plain.i2 | 23052 (22910-23288) | 28005 (27380-29214) | 1.21 | 26.3 | 14.8 | 0 |
| q_mixed_plain | 69145 (67451-69739) | 84002 (82127-87624) | 1.21 | 26.0 | 14.6 | 0 |
| q_mixed.i0 | 18268 (18250-18325) | 23807 (23620-23953) | 1.30 | 27.5 | 15.6 | 0 |
| q_mixed.i1 | 18280 (18274-18292) | 23809 (23698-23955) | 1.30 | 27.9 | 15.7 | 0 |
| q_mixed.i2 | 14259 (14166-14266) | 22007 (21882-22068) | 1.54 | 28.8 | 14.2 | 0 |
| q_mixed.i3 | 20801 (20791-20860) | 23021 (22952-23156) | 1.11 | 62.9 | 24.7 | 0 |
| q_mixed | 57033 (56660-57059) | 88015 (87514-88260) | 1.54 | 33.0 | 16.5 | 0 |

## q_base.c8 at scale 60 (median of 3, range in brackets)

| scenario | 1.0.8 msg/s | 1.1.0 msg/s | 1.1.0/1.0.8 | CPU us/pkg 1.0.8 | CPU us/pkg 1.1.0 | missing (worst) |
|---|---|---|---|---|---|---|
| q_base.c8 | 72840 (72735-73337) | 83354 (81240-86897) | 1.14 | 23.4 | 15.0 | 0 |

## full (median of 3, range in brackets)

| scenario | 1.0.8 msg/s | 1.1.0 msg/s | 1.1.0/1.0.8 | CPU us/pkg 1.0.8 | CPU us/pkg 1.1.0 | missing (worst) |
|---|---|---|---|---|---|---|
| payload.p64.c1 | 34798 (30590-35881) | 47224 (46223-47320) | 1.36 | 21.0 | 10.8 | 0 |
| payload.p64.c2 | 59081 (59004-60837) | 77798 (67161-80898) | 1.32 | 22.0 | 13.6 | 0 |
| payload.p64.c4 | 74766 (74749-74944) | 92439 (84376-92624) | 1.24 | 24.6 | 13.0 | 0 |
| payload.p64.c8 | 74579 (74476-77510) | 87896 (84590-92095) | 1.18 | 24.5 | 13.4 | 0 |
| payload.p200.c1 | 36522 (35984-37258) | 46249 (45245-48556) | 1.27 | 20.3 | 11.1 | 0 |
| payload.p200.c2 | 57246 (55755-58995) | 78045 (72087-80809) | 1.36 | 22.4 | 13.9 | 0 |
| payload.p200.c4 | 72039 (72014-74693) | 88209 (88061-88440) | 1.22 | 24.6 | 13.6 | 0 |
| payload.p200.c8 | 77352 (74290-77368) | 87749 (83802-91843) | 1.13 | 24.5 | 13.8 | 0 |
| payload.p4096.c1 | 33020 (32918-34086) | 42253 (38098-43158) | 1.28 | 22.2 | 12.6 | 0 |
| payload.p4096.c2 | 53989 (53881-54107) | 69504 (69262-71784) | 1.29 | 24.2 | 14.4 | 0 |
| payload.p4096.c4 | 66814 (64686-66845) | 74608 (71934-77521) | 1.12 | 26.6 | 14.7 | 0 |
| payload.p4096.c8 | 68849 (68774-69019) | 74009 (73992-80236) | 1.07 | 27.1 | 14.8 | 0 |
| payload64k.c1 | 11396 (9746-12946) | 16133 (14975-16171) | 1.42 | 84.5 | 33.0 | 0 |
| payload64k.c2 | 17623 (16204-19441) | 21398 (17543-21472) | 1.21 | 92.0 | 41.0 | 0 |
| payload64k.c4 | 19328 (19323-21426) | 23999 (21286-24007) | 1.24 | 101.5 | 46.0 | 0 |
| payload64k.c8 | 21086 (19120-21162) | 21201 (21060-23852) | 1.01 | 110.0 | 51.5 | 0 |
| fanout.c1.mreplicant.n1 | 35368 (33618-38817) | 46228 (43246-48559) | 1.31 | 21.1 | 11.4 | 0 |
| fanout.c1.mreplicant.n3 | 18945 (18765-20250) | 23420 (22109-23983) | 1.24 | 10.1 | 7.7 | 0 |
| fanout.c1.mspreader.n1 | 31072 (30554-31563) | 45148 (42256-45151) | 1.45 | 20.3 | 10.9 | 0 |
| fanout.c1.mspreader.n3 | 30545 (30176-31488) | 43246 (42288-46220) | 1.42 | 20.8 | 11.2 | 0 |
| fanout.c4.mreplicant.n1 | 74734 (71979-74783) | 88204 (88106-92329) | 1.18 | 24.5 | 12.9 | 0 |
| fanout.c4.mreplicant.n3 | 39670 (39647-40696) | 46208 (44114-46231) | 1.16 | 12.8 | 8.6 | 0 |
| fanout.c4.mspreader.n1 | 72053 (67354-74956) | 86928 (81154-88009) | 1.21 | 24.8 | 13.2 | 0 |
| fanout.c4.mspreader.n3 | 72209 (69500-74994) | 87997 (84685-88123) | 1.22 | 24.0 | 13.3 | 0 |
| fanout.c8.mreplicant.n1 | 74526 (74406-77731) | 91769 (87618-91947) | 1.23 | 24.8 | 13.7 | 0 |
| fanout.c8.mreplicant.n3 | 42154 (41961-42275) | 45013 (43903-45958) | 1.07 | 13.3 | 8.8 | 0 |
| fanout.c8.mspreader.n1 | 77302 (74653-77701) | 87386 (84174-87714) | 1.13 | 24.4 | 13.3 | 0 |
| fanout.c8.mspreader.n3 | 77153 (74505-77411) | 91733 (87698-92054) | 1.19 | 24.3 | 13.8 | 0 |
| limits.n1 | 60917 (60615-61040) | 77833 (74573-80871) | 1.28 | 21.8 | 13.2 | 0 |
| limits.n3 | 33563 (32474-35294) | 41243 (35486-42183) | 1.23 | 12.0 | 9.0 | 0 |
| limits_time | 61060 (55806-62781) | 77745 (74922-80864) | 1.27 | 22.6 | 13.6 | 0 |
| ordering.c1 | 7840 (7791-7916) | 15761 (15630-15798) | 2.01 | 22.6 | 10.0 | 0 |
| ordering.c2 | 8281 (8263-8300) | 17434 (17289-17592) | 2.11 | 23.7 | 10.7 | 0 |
| ordering.c8 | 8280 (8260-8336) | 17715 (17556-17877) | 2.14 | 24.9 | 9.5 | 0 |
| filter.c1.froot | 34823 (32140-35475) | 55608 (50033-58733) | 1.60 | 42.2 | 17.8 | 0 |
| filter.c1.fclient | 34093 (31597-34186) | 53993 (52586-59176) | 1.58 | 43.7 | 18.0 | 0 |
| filter.c2.froot | 62824 (62456-64598) | 102218 (92660-102428) | 1.63 | 46.9 | 20.1 | 0 |
| filter.c2.fclient | 59099 (57088-60696) | 102158 (102140-102203) | 1.73 | 50.4 | 22.0 | 0 |
| filter.c8.froot | 88179 (87741-88396) | 113544 (113240-114091) | 1.29 | 52.6 | 22.1 | 0 |
| filter.c8.fclient | 88143 (87919-88196) | 113809 (107455-113838) | 1.29 | 58.8 | 22.2 | 0 |
| mixed_plain.i0 | 25765 (24509-26182) | 32631 (30821-32716) | 1.27 | 25.6 | 13.6 | 0 |
| mixed_plain.i1 | 25785 (24524-26199) | 31158 (29450-33224) | 1.21 | 29.4 | 13.5 | 0 |
| mixed_plain.i2 | 25799 (24538-26215) | 30205 (28185-30615) | 1.17 | 34.2 | 14.0 | 0 |
| mixed_plain | 77294 (73527-78546) | 90492 (84442-91702) | 1.17 | 29.5 | 13.7 | 0 |
| mixed.i0 | 21962 (21663-22159) | 29091 (28710-29644) | 1.32 | 28.0 | 13.8 | 0 |
| mixed.i1 | 21726 (21433-22171) | 29555 (28732-29669) | 1.36 | 31.7 | 13.8 | 0 |
| mixed.i2 | 7017 (6821-7451) | 11947 (11890-12042) | 1.70 | 34.2 | 12.8 | 0 |
| mixed.i3 | 23898 (23835-24418) | 27114 (26786-27207) | 1.13 | 85.6 | 22.3 | 0 |
| mixed | 28060 (27275-29793) | 47762 (47533-48137) | 1.70 | 39.2 | 14.7 | 0 |

## fast.c1 against main (median of 10, range in brackets)

| scenario | 1.0.8 msg/s | main 0a38bbf msg/s | 1.1.0 msg/s | 1.1.0/1.0.8 | 1.1.0/main 0a38bbf | CPU us/pkg 1.0.8 | CPU us/pkg main 0a38bbf | CPU us/pkg 1.1.0 | missing (worst) |
|---|---|---|---|---|---|---|---|---|---|
| fast.c1 | 30674 (29937-31527) | 44681 (41599-47972) | 44698 (42874-47154) | 1.46 | 1.00 | 17.3 | 11.8 | 11.9 | 0 |

## Notes on 1.1.0

- No scenario is slower than 1.0.8. The smallest gain is payload64k.c8
  (packages of 64 KiB with 8 children), where both builds are bound by Redis on
  the same machine.
- With ordering (fast_ordering, q_ordering, ordering.*) 1.1.0 delivers about
  twice what 1.0.8 does, in strict order for any number of children; towards a
  target 1 ms away (fast_ordering_remote) it follows the 6000/s feed, where 1.0.8
  delivers about 1550/s.
- fast.c1 was also measured against main before 1.1.0 over 10 rounds because one
  pre-release run of 5 rounds had read 0.92; over 10 rounds 1.1.0 and main are
  equal (1.00), with the same instructions per package counted by callgrind.

# Across versions (1.0.7 to 1.1.2)

Every version published since 1.0.7, measured on the same machine in one session
with one harness (bench/ of v1.1.2), the builds interleaved. The sections above
stay as they were: each compared two builds with the harness of its day, so their
figures are not comparable with each other or with these.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/juanmitaboada/redismultiplexer/raw/HEAD/docs/images/bench/fast-across-versions-dark.svg?sanitize=true"><img alt="Bar chart of the fast tier's throughput in messages per second, versions 1.0.7, 1.0.8, 1.1.0, 1.1.1 and 1.1.2, with one, two and eight children" src="../docs/images/bench/fast-across-versions-light.svg" width="760"></picture></p>

## Environment

| Item | Value |
|---|---|
| Machine | as for 1.0.7 above (i7-1250U laptop, 12 logical CPUs, 30 GiB), Ubuntu 26.04.1 LTS, kernel 7.0.0-44-generic |
| Redis | 8.0.5, local, 127.0.0.1:6390, no persistence |
| 1.0.7 | the crate published on crates.io, with its own Cargo.lock (2022); its program code is the tree this repository started from |
| 1.0.8 | the tag v1.0.8 (b5f2b11); a git tag only, never published on crates.io |
| 1.1.0, 1.1.1, 1.1.2 | the tags v1.1.0 (f90e4655), v1.1.1 (e655c8c), v1.1.2 (a3c571d), each with its Cargo.lock |
| Build | `cargo build --locked --release`, rustc 1.99.1, each version in its own target directory |
| Harness | bench/ of v1.1.2, Python 3.14.4 |
| Date | 2026-11-24 22:44 to 2026-11-25 01:48 (Europe/Madrid); the recheck below 2026-11-25 05:57 |

## How it was measured

The program was pinned to cores 0-3 and the harness (with the delay proxy and the
feeder of `fast_ordering_remote`) to cores 4-11, the machine otherwise idle. The
versions were run in turns, the first version of each round rotating, with a check
before every run that no other program, harness or Redis client was there:

```sh
# one run; <selection> as below, <version> one of the five
taskset -c 4-11 python3 bench/rmbench.py run <selection> --label rust-<version> \
    --cmd 'taskset -c 0-3 <binary> {config}' \
    --redis redis://127.0.0.1:6390 --results <dir>
# fast: --tag fast, 10 rounds
# deep: --tag quick --scale 30 --max-bytes 2147483648 --timeout 600, 3 rounds
# q_base.c8: --scenario q_base.c8 --scale 60 (same limits), 3 rounds
# full: --tag full, 3 rounds
# spreader with ordering: --scenarios extra-scenarios.toml with --tag fast and
#   --tag full, in the same rounds
```

bench/scenarios.toml has no scenario with spreader and ordering together, so these
rows come from a scenario file kept outside the repository, run in the same rounds:

```toml
[defaults]
transport = "list"
count = 20000
payload = 200
children = 2
mode = "replicant"
clients = 1
ordering = false
filter = "off"
limits = "off"

[[scenario]]
name = "fast_fanout_ordering"
tags = ["fast"]
duration = 5
count = 900000
mode = "spreader"
clients = 3
ordering = true

[[scenario]]
name = "fanout_ordering"
tags = ["full"]
mode = "spreader"
clients = 3
ordering = true
children = [1, 2, 8]
```

The reading was fixed before the run. A round of a part is left out for every
version when any version has a run that is not `ok` (except the one declared
below) or misses a package; per scenario the tables give the median and the range
of msg/s over the rounds kept, and the CPU per package. With ordering, msg/s counts
the packages delivered to the targets, as in the 1.1.0 section.

Rounds kept: fast 9 of 10, spreader with ordering (fast) 10 of 10,
deep 3 of 3, q_base.c8 3 of 3, full 3 of 3, spreader with
ordering (full) 3 of 3. No run of any version missed a package.

## fast (time box 5 s)

msg/s, median of the kept rounds (range in brackets):

| scenario | 1.0.7 | 1.0.8 | 1.1.0 | 1.1.1 | 1.1.2 | 1.1.2/1.0.7 | 1.1.2/1.1.1 | missing (worst) |
|---|---|---|---|---|---|---|---|---|
| fast.c1 | 932 (915-934) | 32826 (31640-34402) | 46478 (45485-48755) | 45153 (41589-48905) | 45342 (41755-47366) | 48.63 | 1.00 | 0 |
| fast.c2 | 1858 (1830-1867) | 61424 (56641-64059) | 78300 (76592-82328) | 76187 (73682-78767) | 75073 (71112-78202) | 40.40 | 0.99 | 0 |
| fast.c8 | 7324 (7226-7326) | 74630 (70267-79440) | 88237 (82421-91896) | 83430 (79812-92421) | 86087 (79480-91212) | 11.75 | 1.03 | 0 |
| fast_fanout | 1864 (1841-1866) | 59810 (56730-62396) | 76315 (73347-80060) | 75476 (71715-76752) | 74498 (73913-77166) | 39.96 | 0.99 | 0 |
| fast_ordering | 1276 (1148-1419) | 47389 (45897-49116) | 87018 (84359-90584) | 86762 (81772-93363) | 87056 (84558-91309) | 68.24 | 1.00 | 0 |
| fast_filter | 1864 (1848-1866) | 61722 (59722-63758) | 98075 (95361-102071) | 96834 (95133-99482) | 96138 (94824-99266) | 51.57 | 0.99 | 0 |
| fast_limits | 1864 (1843-1867) | 59291 (56465-61542) | 75035 (71297-77560) | 74750 (71715-76321) | 74307 (72837-75414) | 39.88 | 0.99 | 0 |
| fast_ordering_remote | no exit after SIGINT | 1361 (941-1584) | 6000 (5979-6005) | 5994 (5982-6010) | 5996 (5987-6010) | - | 1.00 | 0 |
| fast_fanout_ordering | 1290 (1140-1446) | 47769 (46297-50866) | 92918 (86403-96640) | 88611 (85940-91691) | 87699 (86136-90786) | 67.97 | 0.99 | 0 |

CPU per package, microseconds (user plus system time over the packages delivered):

| scenario | 1.0.7 | 1.0.8 | 1.1.0 | 1.1.1 | 1.1.2 |
|---|---|---|---|---|---|
| fast.c1 | 73.7 | 16.6 | 11.2 | 11.9 | 11.6 |
| fast.c2 | 42.6 | 20.1 | 14.3 | 14.9 | 15.0 |
| fast.c8 | 28.4 | 23.0 | 14.2 | 14.9 | 14.6 |
| fast_fanout | 42.7 | 20.8 | 14.6 | 14.9 | 15.2 |
| fast_ordering | 48.1 | 20.8 | 10.8 | 10.8 | 10.7 |
| fast_filter | 83.2 | 43.7 | 22.4 | 22.8 | 23.1 |
| fast_limits | 42.5 | 21.0 | 15.0 | 15.2 | 15.2 |
| fast_ordering_remote | - | 66.9 | 15.7 | 15.9 | 14.7 |
| fast_fanout_ordering | 48.8 | 20.7 | 10.0 | 10.5 | 10.5 |

## deep: quick at scale 30

msg/s, median of the kept rounds (range in brackets):

| scenario | 1.0.7 | 1.0.8 | 1.1.0 | 1.1.1 | 1.1.2 | 1.1.2/1.0.7 | 1.1.2/1.1.1 | missing (worst) |
|---|---|---|---|---|---|---|---|---|
| q_base.c1 | 931 (929-932) | 32713 (31378-36300) | 44839 (41558-44977) | 44911 (42241-48150) | 45530 (44947-47080) | 48.90 | 1.01 | 0 |
| q_base.c2 | 1860 (1858-1864) | 61940 (59030-62789) | 78621 (75325-81491) | 74685 (72793-77812) | 77348 (74019-79983) | 41.58 | 1.04 | 0 |
| q_base.c8 | 6985 (6983-7328) | 76045 (75215-78801) | 90515 (86759-91209) | 85112 (84918-91691) | 89169 (84734-90049) | 12.77 | 1.05 | 0 |
| q_fanout | 1864 (1861-1866) | 59505 (59314-60465) | 79050 (70037-81839) | 77855 (77850-78734) | 78274 (78237-78594) | 41.99 | 1.01 | 0 |
| q_limits | 1864 (1858-1865) | 61478 (59289-62235) | 77647 (77501-78278) | 77405 (77394-79088) | 78416 (76596-80408) | 42.07 | 1.01 | 0 |
| q_payload4k | 1864 (1861-1865) | 53801 (53058-53967) | 73192 (72421-74307) | 71778 (69044-73248) | 71460 (66855-72478) | 38.34 | 1.00 | 0 |
| q_ordering | 1780 (1779-1782) | 36599 (35670-37142) | 72821 (72455-73515) | 71929 (71372-72739) | 71763 (70990-74585) | 40.31 | 1.00 | 0 |
| q_filter.froot | 1859 (1857-1862) | 63563 (63046-65559) | 99733 (99018-102541) | 100355 (95173-101018) | 100498 (100486-104722) | 54.06 | 1.00 | 0 |
| q_filter.fclient | 1864 (1862-1865) | 57988 (57453-58030) | 99648 (99082-102500) | 101180 (96336-103246) | 100334 (98000-102713) | 53.83 | 0.99 | 0 |
| q_mixed_plain.i0 | 1862 (1862-1864) | 25232 (23098-25882) | 30996 (30450-31921) | 30124 (28816-31218) | 30388 (28624-30419) | 16.32 | 1.01 | 0 |
| q_mixed_plain.i1 | 1862 (1862-1864) | 25147 (23546-25612) | 30415 (30267-33621) | 30315 (28258-32406) | 30048 (28740-30139) | 16.13 | 0.99 | 0 |
| q_mixed_plain.i2 | 1862 (1862-1864) | 24054 (23175-24074) | 29189 (28964-30333) | 28761 (28204-29576) | 28519 (27598-28829) | 15.31 | 0.99 | 0 |
| q_mixed_plain | 5587 (5587-5591) | 72151 (69296-72210) | 87551 (86877-90980) | 86266 (84598-88712) | 85540 (82779-86470) | 15.31 | 0.99 | 0 |
| q_mixed.i0 | 1855 (1855-1855) | 19379 (18965-19674) | 25454 (24083-26418) | 24189 (23909-24675) | 24221 (23988-25256) | 13.06 | 1.00 | 0 |
| q_mixed.i1 | 1855 (1855-1855) | 19329 (18942-19675) | 25456 (24085-26469) | 24231 (23872-24635) | 24264 (23990-25171) | 13.08 | 1.00 | 0 |
| q_mixed.i2 | 1769 (1769-1769) | 15024 (14714-15126) | 23141 (22144-24062) | 22232 (22098-22654) | 22288 (22095-22979) | 12.60 | 1.00 | 0 |
| q_mixed.i3 | 1855 (1855-1855) | 22163 (21587-22447) | 24518 (23278-25451) | 23377 (23190-23906) | 23408 (23263-24294) | 12.62 | 1.00 | 0 |
| q_mixed | 7075 (7075-7076) | 60092 (58852-60497) | 92552 (88564-96236) | 88916 (88378-90601) | 89142 (88370-91901) | 12.60 | 1.00 | 0 |

CPU per package, microseconds (user plus system time over the packages delivered):

| scenario | 1.0.7 | 1.0.8 | 1.1.0 | 1.1.1 | 1.1.2 |
|---|---|---|---|---|---|
| q_base.c1 | 68.0 | 17.1 | 11.4 | 11.3 | 11.3 |
| q_base.c2 | 48.0 | 20.5 | 13.2 | 14.0 | 14.3 |
| q_base.c8 | 27.9 | 22.0 | 13.5 | 14.5 | 13.9 |
| q_fanout | 37.5 | 19.8 | 13.9 | 14.4 | 14.5 |
| q_limits | 38.0 | 19.8 | 13.3 | 13.6 | 13.8 |
| q_payload4k | 39.2 | 22.0 | 15.2 | 15.3 | 15.2 |
| q_ordering | 42.7 | 20.4 | 11.6 | 11.1 | 11.3 |
| q_filter.froot | 74.8 | 42.8 | 20.3 | 21.3 | 21.7 |
| q_filter.fclient | 76.1 | 45.6 | 22.1 | 21.8 | 21.6 |
| q_mixed_plain.i0 | 30.3 | 24.6 | 14.0 | 14.0 | 14.1 |
| q_mixed_plain.i1 | 31.9 | 25.2 | 13.9 | 14.1 | 14.2 |
| q_mixed_plain.i2 | 32.0 | 25.0 | 14.2 | 14.4 | 14.7 |
| q_mixed_plain | 31.7 | 24.9 | 14.1 | 14.2 | 14.3 |
| q_mixed.i0 | 32.6 | 26.9 | 14.5 | 15.2 | 15.2 |
| q_mixed.i1 | 32.2 | 27.4 | 14.4 | 15.2 | 15.2 |
| q_mixed.i2 | 31.6 | 28.0 | 13.3 | 13.9 | 14.0 |
| q_mixed.i3 | 62.2 | 61.1 | 23.3 | 24.1 | 24.1 |
| q_mixed | 36.4 | 32.3 | 15.4 | 16.1 | 16.1 |

## q_base.c8 at scale 60

msg/s, median of the kept rounds (range in brackets):

| scenario | 1.0.7 | 1.0.8 | 1.1.0 | 1.1.1 | 1.1.2 | 1.1.2/1.0.7 | 1.1.2/1.1.1 | missing (worst) |
|---|---|---|---|---|---|---|---|---|
| q_base.c8 | 7140 (7126-7143) | 76527 (75806-78560) | 85154 (83981-95096) | 89335 (84867-92950) | 87276 (85179-92901) | 12.22 | 0.98 | 0 |

CPU per package, microseconds (user plus system time over the packages delivered):

| scenario | 1.0.7 | 1.0.8 | 1.1.0 | 1.1.1 | 1.1.2 |
|---|---|---|---|---|---|
| q_base.c8 | 28.3 | 22.8 | 14.6 | 13.9 | 14.3 |

## full

msg/s, median of the kept rounds (range in brackets):

| scenario | 1.0.7 | 1.0.8 | 1.1.0 | 1.1.1 | 1.1.2 | 1.1.2/1.0.7 | 1.1.2/1.1.1 | missing (worst) |
|---|---|---|---|---|---|---|---|---|
| payload.p64.c1 | 932 (930-932) | 32899 (28836-37951) | 41452 (36894-49658) | 46222 (43255-48391) | 48307 (42259-48368) | 51.85 | 1.05 | 0 |
| payload.p64.c2 | 1860 (1838-1862) | 57108 (49069-57520) | 80779 (69634-80884) | 77603 (72051-77708) | 74743 (72038-80763) | 40.18 | 0.96 | 0 |
| payload.p64.c4 | 3122 (3121-3124) | 77621 (69539-77713) | 92300 (88179-92450) | 84577 (80927-92820) | 92382 (92354-92393) | 29.59 | 1.09 | 0 |
| payload.p64.c8 | 5331 (5325-5333) | 80378 (77364-80494) | 91972 (87714-92068) | 87709 (87568-92375) | 91922 (91852-92118) | 17.24 | 1.05 | 0 |
| payload.p200.c1 | 930 (929-934) | 37224 (35860-38796) | 44261 (41457-46299) | 44201 (44192-48536) | 40625 (40469-44253) | 43.67 | 0.92 | 0 |
| payload.p200.c2 | 1855 (1849-1865) | 60840 (57266-62761) | 74664 (65054-80772) | 77854 (63139-80809) | 77533 (72091-84329) | 41.80 | 1.00 | 0 |
| payload.p200.c4 | 3124 (3120-3125) | 74802 (74710-77675) | 92346 (92305-92438) | 88241 (84247-92408) | 88272 (88171-92399) | 28.26 | 1.00 | 0 |
| payload.p200.c8 | 5333 (5330-5351) | 77115 (74182-77212) | 91899 (91828-91907) | 91761 (83957-91935) | 91809 (91794-92151) | 17.22 | 1.00 | 0 |
| payload.p4096.c1 | 934 (930-934) | 34027 (32897-34607) | 43055 (39965-44190) | 40575 (39732-44089) | 40427 (39661-44080) | 43.30 | 1.00 | 0 |
| payload.p4096.c2 | 1857 (1856-1865) | 55363 (53984-55382) | 69386 (69250-74518) | 74568 (74565-74644) | 74412 (67030-74535) | 40.08 | 1.00 | 0 |
| payload.p4096.c4 | 3121 (3121-3690) | 66879 (64784-66925) | 74501 (71807-74750) | 74560 (74506-74795) | 74624 (74614-77488) | 23.91 | 1.00 | 0 |
| payload.p4096.c8 | 5329 (5317-7274) | 68836 (68816-68998) | 80465 (80014-81028) | 80302 (77117-80385) | 80202 (77053-80605) | 15.05 | 1.00 | 0 |
| payload64k.c1 | 912 (884-927) | 12917 (11444-12929) | 16118 (12113-16139) | 17642 (16194-17662) | 16108 (13039-16151) | 17.67 | 0.91 | 0 |
| payload64k.c2 | 1842 (1828-1845) | 19356 (17592-21544) | 16042 (16025-21462) | 19333 (16190-19368) | 19311 (17543-21502) | 10.48 | 1.00 | 0 |
| payload64k.c4 | 3594 (1278-3659) | 19313 (17569-21308) | 24005 (19177-24011) | 24010 (21407-24028) | 24018 (19202-24086) | 6.68 | 1.00 | 0 |
| payload64k.c8 | 6918 (1549-6946) | 21150 (19040-21185) | 23778 (23523-23822) | 23824 (21030-23941) | 21247 (21200-23765) | 3.07 | 0.89 | 0 |
| fanout.c1.mreplicant.n1 | 928 (924-934) | 38137 (26261-38746) | 47328 (41312-47359) | 46329 (39896-47348) | 47282 (47271-47381) | 50.94 | 1.02 | 0 |
| fanout.c1.mreplicant.n3 | 933 (928-933) | 18064 (16471-18920) | 24248 (21561-24570) | 23960 (20981-24583) | 24263 (22038-24880) | 26.01 | 1.01 | 0 |
| fanout.c1.mspreader.n1 | 930 (924-934) | 30575 (28818-31546) | 48509 (44123-48516) | 47347 (46298-47430) | 46222 (43202-48479) | 49.72 | 0.98 | 0 |
| fanout.c1.mspreader.n3 | 933 (930-933) | 30077 (28040-30560) | 42290 (31280-47380) | 45204 (42177-48457) | 47302 (45143-48466) | 50.68 | 1.05 | 0 |
| fanout.c4.mreplicant.n1 | 3122 (3119-3126) | 77506 (72130-77586) | 88047 (81012-92400) | 92331 (88302-92380) | 92405 (88218-92501) | 29.60 | 1.00 | 0 |
| fanout.c4.mreplicant.n3 | 3122 (3121-3122) | 40389 (40360-42067) | 47292 (45032-47299) | 46119 (44028-47471) | 46160 (46134-46496) | 14.79 | 1.00 | 0 |
| fanout.c4.mspreader.n1 | 3121 (3120-3122) | 74577 (71997-74623) | 88062 (88048-88159) | 72173 (69829-92323) | 92373 (88063-92392) | 29.59 | 1.28 | 0 |
| fanout.c4.mspreader.n3 | 3119 (3115-3124) | 77558 (71872-77568) | 92300 (88121-92354) | 88196 (88063-88688) | 92424 (88032-92437) | 29.64 | 1.05 | 0 |
| fanout.c8.mreplicant.n1 | 5332 (5330-5336) | 77132 (74609-80365) | 87825 (87669-92086) | 91911 (91869-92294) | 91813 (91568-91954) | 17.22 | 1.00 | 0 |
| fanout.c8.mreplicant.n3 | 5334 (5321-5336) | 42005 (41949-42947) | 47050 (44889-47096) | 44696 (43900-47266) | 47122 (47033-47149) | 8.83 | 1.05 | 0 |
| fanout.c8.mspreader.n1 | 5336 (5329-5339) | 77167 (74633-77236) | 91872 (91783-92081) | 91876 (91685-91951) | 92075 (87967-92116) | 17.26 | 1.00 | 0 |
| fanout.c8.mspreader.n3 | 5329 (5323-7285) | 77019 (74541-77174) | 91687 (87496-91978) | 92032 (91964-92047) | 92050 (91743-92112) | 17.27 | 1.00 | 0 |
| limits.n1 | 1861 (1842-1864) | 60712 (56949-60992) | 80788 (74720-80903) | 80838 (80787-80853) | 77687 (74473-80893) | 41.75 | 0.96 | 0 |
| limits.n3 | 1864 (1862-1865) | 34049 (33689-34161) | 42160 (38788-43120) | 42118 (42116-42162) | 39639 (35446-41236) | 21.26 | 0.94 | 0 |
| limits_time | 1864 (1842-1865) | 59014 (55632-62958) | 77655 (77582-80856) | 80785 (57557-80790) | 77663 (69500-80808) | 41.65 | 0.96 | 0 |
| ordering.c1 | 841 (839-845) | 7890 (7875-7948) | 15976 (15195-16410) | 16000 (15748-16261) | 16252 (15845-16403) | 19.33 | 1.02 | 0 |
| ordering.c2 | 1542 (1535-1543) | 8282 (8257-9032) | 17396 (17385-17538) | 17529 (17445-17569) | 17537 (17407-17538) | 11.37 | 1.00 | 0 |
| ordering.c8 | 4150 (4138-4160) | 8389 (8351-9172) | 17837 (17716-17846) | 17696 (17558-17847) | 17706 (17705-17841) | 4.27 | 1.00 | 0 |
| filter.c1.froot | 926 (920-928) | 34875 (33112-36725) | 58927 (54048-64453) | 62678 (54002-64544) | 60479 (57066-62337) | 65.33 | 0.96 | 0 |
| filter.c1.fclient | 926 (924-933) | 37474 (30550-38114) | 53934 (48785-60615) | 51354 (45552-58836) | 51371 (44508-55651) | 55.50 | 1.00 | 0 |
| filter.c2.froot | 1845 (1845-1865) | 64822 (64604-66838) | 102096 (65533-107906) | 96970 (78401-102482) | 102459 (102078-107836) | 55.53 | 1.06 | 0 |
| filter.c2.fclient | 1857 (1847-1865) | 60784 (60707-60792) | 97393 (92476-102103) | 97186 (92761-102128) | 102077 (97051-107760) | 54.98 | 1.05 | 0 |
| filter.c8.froot | 7285 (7274-7295) | 92033 (92024-92140) | 113732 (113575-120920) | 113902 (113384-120822) | 120830 (113577-121027) | 16.59 | 1.06 | 0 |
| filter.c8.fclient | 7265 (5304-7294) | 92151 (92136-92252) | 113612 (113604-113658) | 113870 (113834-113961) | 113807 (113534-113930) | 15.67 | 1.00 | 0 |
| mixed_plain.i0 | 1863 (1863-1864) | 25904 (25445-26083) | 31621 (31076-32098) | 31133 (30612-35078) | 33869 (30620-39378) | 18.18 | 1.09 | 0 |
| mixed_plain.i1 | 1863 (1863-1864) | 25921 (25134-26104) | 32680 (32664-32716) | 31159 (30666-32714) | 31694 (31683-32718) | 17.01 | 1.02 | 0 |
| mixed_plain.i2 | 1863 (1863-1864) | 25770 (25147-26292) | 31114 (30652-31123) | 30677 (30198-31157) | 30688 (30186-30705) | 16.47 | 1.00 | 0 |
| mixed_plain | 5589 (5588-5591) | 77203 (75344-77712) | 93199 (91825-93226) | 91836 (90467-91890) | 91921 (90424-91973) | 16.45 | 1.00 | 0 |
| mixed.i0 | 1853 (1853-1855) | 22440 (21992-22700) | 30005 (29550-30059) | 30029 (29338-30049) | 30035 (30014-30082) | 16.21 | 1.00 | 0 |
| mixed.i1 | 1854 (1853-1855) | 22454 (22008-22713) | 30028 (29575-30081) | 30055 (29360-30072) | 30058 (30037-30105) | 16.22 | 1.00 | 0 |
| mixed.i2 | 1530 (1530-1531) | 7367 (7207-7540) | 12080 (12038-12084) | 12089 (11956-12095) | 12090 (12075-12099) | 7.90 | 1.00 | 0 |
| mixed.i3 | 1854 (1854-1855) | 25096 (24539-25101) | 27544 (27125-27900) | 27941 (27322-27943) | 27908 (27567-27927) | 15.06 | 1.00 | 0 |
| mixed | 6119 (6119-6124) | 29456 (28817-30146) | 48292 (48124-48309) | 48330 (47795-48350) | 48333 (48272-48368) | 7.90 | 1.00 | 0 |
| fanout_ordering.c1 | 841 (838-846) | 7479 (7453-7499) | 16009 (15853-16223) | 16371 (15974-16374) | 15849 (15606-15976) | 18.85 | 0.97 | 0 |
| fanout_ordering.c2 | 1543 (1529-1543) | 8352 (8209-8507) | 17551 (17399-17586) | 17538 (17251-17676) | 17532 (17530-17534) | 11.36 | 1.00 | 0 |
| fanout_ordering.c8 | 4129 (4077-4158) | 8280 (8216-8378) | 17824 (17689-17824) | 17830 (17822-17833) | 17840 (17832-17880) | 4.32 | 1.00 | 0 |

CPU per package, microseconds (user plus system time over the packages delivered):

| scenario | 1.0.7 | 1.0.8 | 1.1.0 | 1.1.1 | 1.1.2 |
|---|---|---|---|---|---|
| payload.p64.c1 | 70.4 | 20.1 | 10.8 | 10.7 | 11.1 |
| payload.p64.c2 | 41.6 | 20.8 | 13.3 | 12.6 | 13.0 |
| payload.p64.c4 | 37.1 | 24.4 | 13.0 | 12.4 | 13.0 |
| payload.p64.c8 | 32.4 | 24.6 | 13.2 | 13.1 | 13.4 |
| payload.p200.c1 | 71.8 | 21.0 | 11.1 | 10.9 | 11.2 |
| payload.p200.c2 | 42.6 | 21.9 | 12.5 | 13.8 | 14.1 |
| payload.p200.c4 | 36.7 | 24.1 | 13.2 | 13.1 | 13.0 |
| payload.p200.c8 | 32.2 | 24.8 | 13.4 | 13.4 | 13.6 |
| payload.p4096.c1 | 73.1 | 21.7 | 12.1 | 11.9 | 12.0 |
| payload.p4096.c2 | 42.9 | 25.0 | 14.2 | 14.5 | 15.0 |
| payload.p4096.c4 | 38.5 | 26.2 | 13.8 | 14.0 | 14.0 |
| payload.p4096.c8 | 34.5 | 27.0 | 14.7 | 14.7 | 14.6 |
| payload64k.c1 | 198.5 | 85.5 | 33.0 | 33.0 | 32.5 |
| payload64k.c2 | 151.0 | 94.5 | 34.0 | 38.5 | 39.0 |
| payload64k.c4 | 175.0 | 102.5 | 46.0 | 46.5 | 46.0 |
| payload64k.c8 | 193.5 | 111.0 | 51.0 | 51.0 | 51.0 |
| fanout.c1.mreplicant.n1 | 71.7 | 19.9 | 11.4 | 11.5 | 11.3 |
| fanout.c1.mreplicant.n3 | 25.0 | 10.3 | 7.4 | 7.1 | 7.3 |
| fanout.c1.mspreader.n1 | 73.1 | 19.6 | 10.8 | 11.0 | 11.0 |
| fanout.c1.mspreader.n3 | 69.1 | 20.5 | 11.1 | 11.2 | 11.2 |
| fanout.c4.mreplicant.n1 | 35.6 | 23.9 | 13.2 | 13.1 | 12.9 |
| fanout.c4.mreplicant.n3 | 16.0 | 12.7 | 8.5 | 8.5 | 8.7 |
| fanout.c4.mspreader.n1 | 35.4 | 24.2 | 13.0 | 12.0 | 13.1 |
| fanout.c4.mspreader.n3 | 36.4 | 23.9 | 13.2 | 13.2 | 13.1 |
| fanout.c8.mreplicant.n1 | 32.2 | 24.6 | 13.6 | 13.3 | 13.5 |
| fanout.c8.mreplicant.n3 | 14.7 | 13.0 | 8.6 | 8.4 | 8.7 |
| fanout.c8.mspreader.n1 | 31.3 | 24.4 | 13.4 | 13.4 | 13.5 |
| fanout.c8.mspreader.n3 | 31.2 | 24.4 | 13.3 | 13.6 | 13.7 |
| limits.n1 | 40.7 | 22.2 | 13.4 | 13.7 | 12.5 |
| limits.n3 | 17.1 | 12.1 | 9.0 | 9.0 | 8.9 |
| limits_time | 42.6 | 22.0 | 12.5 | 13.2 | 12.5 |
| ordering.c1 | 74.8 | 22.5 | 9.9 | 10.1 | 9.9 |
| ordering.c2 | 46.7 | 24.3 | 11.0 | 11.0 | 11.0 |
| ordering.c8 | 35.1 | 25.2 | 9.3 | 9.1 | 9.4 |
| filter.c1.froot | 149.0 | 41.6 | 16.9 | 17.4 | 17.6 |
| filter.c1.fclient | 150.7 | 44.1 | 17.5 | 18.0 | 17.3 |
| filter.c2.froot | 84.1 | 47.5 | 20.4 | 19.5 | 20.5 |
| filter.c2.fclient | 80.9 | 48.8 | 21.1 | 21.2 | 21.9 |
| filter.c8.froot | 59.0 | 53.3 | 21.6 | 21.6 | 21.6 |
| filter.c8.fclient | 61.0 | 58.7 | 22.3 | 22.2 | 22.2 |
| mixed_plain.i0 | 31.8 | 25.7 | 13.3 | 13.3 | 13.6 |
| mixed_plain.i1 | 35.6 | 29.4 | 13.2 | 13.3 | 13.5 |
| mixed_plain.i2 | 40.7 | 34.3 | 13.8 | 13.4 | 13.6 |
| mixed_plain | 36.1 | 30.0 | 13.4 | 13.4 | 13.5 |
| mixed.i0 | 35.6 | 28.2 | 13.7 | 13.6 | 13.6 |
| mixed.i1 | 38.1 | 31.3 | 13.7 | 13.6 | 13.7 |
| mixed.i2 | 40.4 | 34.8 | 12.6 | 12.5 | 12.6 |
| mixed.i3 | 86.0 | 85.7 | 21.9 | 21.6 | 22.2 |
| mixed | 44.6 | 39.4 | 14.5 | 14.4 | 14.6 |
| fanout_ordering.c1 | 79.0 | 23.4 | 11.6 | 11.6 | 11.8 |
| fanout_ordering.c2 | 48.0 | 24.2 | 11.3 | 11.3 | 11.5 |
| fanout_ordering.c8 | 35.2 | 25.9 | 11.2 | 11.3 | 11.3 |

## Recheck of three full cells (median of 10, range in brackets)

In the full tier three cells read 1.1.2 under 1.1.1 with the ranges apart. By the
rule fixed before the run they were measured again, the two versions over 10
interleaved rounds; the ranges overlap in all three, so there is no difference and
the full table keeps the figures of the night.

| scenario | 1.1.1 | 1.1.2 | 1.1.2/1.1.1 |
|---|---|---|---|
| payload.p4096.c2 | 74668 (69294-80790) | 71653 (62573-77650) | 0.96 |
| payload64k.c1 | 15546 (11511-17641) | 15530 (12896-17672) | 1.00 |
| limits.n3 | 42240 (36775-44144) | 40610 (34814-44100) | 0.96 |

## 1.1.0 against 1.1.2, two further runs (median of 10, range in brackets)

In the night's fast tier 1.1.1 and 1.1.2 read 0.95 to 1.00 of 1.1.0, inside the
ranges, and deep's q_mixed_plain 1.1.2/1.1.0 0.98 to 0.99 with the ranges apart. So
1.1.0 and 1.1.2 were measured again, alone, interleaved with the first version
alternating, the fast tier and q_mixed_plain at scale 30, 10 rounds each, in two runs:
the first 2026-11-30 12:26 to 12:45; the second 2026-12-12 18:05 to 18:24. The reading was fixed
before the first run: a scenario reads "1.1.2 slower" when the ratio of the medians is
under 0.97 with the ranges apart ("faster" over 1.03 with the ranges apart), and
counts as a difference only if both runs read it. No scenario does: the ranges overlap
and the ratios are 0.96 to 1.20 (first run); 1.00 to 1.01 (second run). Both runs read lower than
the night for both versions (fast.c8 for 1.1.0: 61253 (first run), 63271 (second run) against
88237 the night), so only the ratios are read.

| scenario | run 1 1.1.0 | run 1 1.1.2 | run 1 ratio | run 2 1.1.0 | run 2 1.1.2 | run 2 ratio | reading |
|---|---|---|---|---|---|---|---|
| fast.c1 | 36512 (32767-47259) | 43885 (36003-47544) | 1.20 | 39403 (35906-43413) | 39574 (34149-41413) | 1.00 | no difference shown |
| fast.c2 | 54519 (43589-79194) | 63548 (51837-81809) | 1.17 | 55013 (50445-74961) | 55354 (51716-55902) | 1.01 | no difference shown |
| fast.c8 | 61253 (60348-93490) | 67046 (59605-89356) | 1.09 | 63271 (58047-63661) | 63168 (55506-63382) | 1.00 | no difference shown |
| fast_fanout | 55587 (50736-83684) | 60713 (50872-81069) | 1.09 | 55988 (52342-56634) | 55881 (51923-56321) | 1.00 | no difference shown |
| fast_ordering | 69529 (65779-98084) | 70409 (61823-81894) | 1.01 | 68219 (61908-69177) | 68446 (63784-69398) | 1.00 | no difference shown |
| fast_filter | 79861 (66630-106275) | 80133 (66477-94289) | 1.00 | 73148 (66620-74438) | 73692 (69752-74374) | 1.01 | no difference shown |
| fast_limits | 60139 (51554-84010) | 58015 (52507-73430) | 0.96 | 56220 (52712-56868) | 56234 (55357-56657) | 1.00 | no difference shown |
| fast_ordering_remote | 5996 (5978-6005) | 5997 (5984-6006) | 1.00 | 5998 (5981-6027) | 5992 (5984-6003) | 1.00 | not read (feed-bound) |
| q_mixed_plain.i0 | 31548 (26004-34366) | 31400 (26806-33101) | 1.00 | 31725 (29580-33849) | 31658 (28911-32886) | 1.00 | no difference shown |
| q_mixed_plain.i1 | 31276 (26829-32162) | 31343 (27420-33256) | 1.00 | 31685 (30765-33864) | 32013 (29147-33339) | 1.01 | no difference shown |
| q_mixed_plain.i2 | 29537 (24763-31401) | 29454 (25310-31175) | 1.00 | 30350 (28007-31038) | 30595 (27804-31362) | 1.01 | no difference shown |
| q_mixed_plain | 88592 (74276-94185) | 88343 (75915-93505) | 1.00 | 91030 (83971-93093) | 91764 (83397-94068) | 1.01 | no difference shown |

## Notes across versions

- 1.0.7 moves at most about 932 packages per second per child: each child waits
  between packages. 1.0.8 removed that wait and is the largest step (35 times with one
  child, fast.c1).
- 1.1.0 is the second step: 1.18 to 1.84 times 1.0.8 in the fast tier, with 0.51 to
  0.71 times its CPU per package, and 1.84 times its delivered rate with ordering
  (1.0.8 passed every package through one queuer thread; 1.1.0 delivers directly and,
  with ordering, through one pipelined sender).
- 1.1.1 and 1.1.2 read 0.95 to 1.00 and 0.96 to 1.00 of 1.1.0 in the night's fast
  tier, inside the ranges; a later 1.1.x reads under an earlier one with the ranges
  apart in 7 cells: the 3 of 1.1.2 against 1.1.1 overlap over 10 rounds (above), and
  q_mixed_plain (deep) 1.1.2/1.1.0 0.98; q_mixed_plain.i0 (deep) 1.1.2/1.1.0 0.98;
  q_mixed_plain.i1 (deep) 1.1.2/1.1.0 0.99; q_mixed_plain.i2 (deep) 1.1.2/1.1.0 0.98.
  Two further runs of 1.1.0 against 1.1.2 (above) show no difference at their
  resolution in any scenario.
- 1.1.1 and 1.1.2 changed error reporting and the planning of spreader with ordering
  when a held-back target refuses; no scenario here makes a target refuse, so the
  spreader-with-ordering rows show the healthy path only.
- `fast_ordering_remote` is fed at 6000 packages per second to a target 1 ms away;
  1.1.x keeps up with the feed and drains before the time box ends, so its figure is a
  lower bound.
- 1.0.7 does not always stop after SIGINT with ordering: in `fast_ordering_remote` (a
  target 1 ms away) it delivered every package but ended `error` in every round (8
  times "no exit 30 s after SIGINT, killed", 2 times "exit code 101 after SIGINT");
  1.0.8 and later stopped in every round. It also failed to stop once in
  `fast_ordering` (round 7), which left that fast round out for every version.
- The full tier drains 20000 packages (2000 of 64 KiB): with 1.0.8 and later a run
  lasts 0.08 to 2.71 s (median per scenario and version; 86 % under 1 s), so start-up
  weighs and the ranges are wide; deep (scale 30) gives the steadier drain figures.
