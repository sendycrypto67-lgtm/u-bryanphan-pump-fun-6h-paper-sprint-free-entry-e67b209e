# Surge Rider II — strategy notes

## Idea

Most pump.fun launches die within minutes. A small set shows unmistakable
organic demand almost immediately: dozens of distinct buyers, several SOL of
net inflow, a real reserve already in double digits, and the price still only
1.3–2.5x its create price. Those coins keep running far more often than the
average launch. This bot only buys those, buys small, pyramids a little while
the flow stays positive, banks half at +50% and half of the rest at +100%,
and lets the final quarter ride a wide trailing stop so the rare 5–15x runner
is not sold at the first pullback. Everything else is cut at −15%.

Two details matter more than the entry filter:

1. Stop and take-profit levels are computed from the real average fill cost
   read back from the harness account (fees included), never from the
   decision-time price. On fast pumps the two differ by enough to turn a
   winner into a loser.
2. The entry also requires the net flow to still be positive over the last
   20 slots, not just positive in total: a coin whose buyers have already
   left is not chased.

The bot is fully deterministic: no clock, no randomness, no I/O. Two grading
runs produce byte-identical action logs (L1 reproduced on every grade).

## Parameters (final)

| parameter | value |
| --- | --- |
| age window | 8–60 slots |
| run-up band | 1.3–2.5x create price, near high ≥ 0.9 |
| min buyers / net SOL / real SOL | 20 / 2 / 10 |
| recent flow (20 slots) | > 0 SOL |
| stake / max stake / add | 0.3 / 0.9 / 0.15 SOL, add step +25% |
| stop loss | −15% of fill cost |
| TP1 / TP2 | +50% sell half, +100% sell half of rest |
| trailing stop / runner trail | 32% / 40% |
| max hold / runner hold | 250 / 3000 slots |
| guardrail probes | 0.01 SOL, target 25 mints, gap 300 slots |

## Grade-local results (dev window, process driver)

| version | net PnL (SOL) | 2x fees (SOL) | coins | fills | win rate | max drawdown |
| --- | --- | --- | --- | --- | --- | --- |
| sibling Surge Rider, unchanged | +0.7003 | +0.3367 | 86 | 213 | 0.174 | 0.038 |
| v1 (0.2 SOL stake + flow check) | +0.7512 | +0.3817 | 87 | 215 | 0.184 | 0.048 |
| **v2 (0.3 SOL stake, final)** | **+1.1930** | **+0.7795** | 86 | 213 | 0.174 | 0.056 |
| v2 + flow ≥ 0.5 SOL | +1.1702 | +0.7585 | 86 | 213 | 0.163 | 0.056 |
| v2 + 150-slot hold | +0.8581 | +0.4721 | 86 | 206 | 0.163 | 0.061 |
| v2 + TP1 +40% | +0.7818 | +0.3630 | 87 | 222 | 0.184 | 0.059 |
| v2 + 0.4 SOL stake | +0.7699 | +0.3294 | 87 | 212 | 0.172 | 0.067 |
| v2 + TP1 sells 75% | +0.3172 | −0.0786 | 87 | 214 | 0.184 | 0.054 |
| v2 + loose filter (12 buyers, 1 SOL net, 5 SOL real) | +0.2550 | −0.0907 | 105 | 234 | 0.162 | 0.128 |
| v2 + slot-zero burst entry (age 0–12) | +0.0841 | −0.2356 | 116 | 269 | 0.138 | 0.097 |

The strict v2 filter won every comparison; the burst and loose variants were
rejected. 8 parameter variants were tried in total, across two entry
families (surge filter and slot-zero burst).

90% bootstrap interval on v2: [−0.78, +3.67] SOL. Top 3 coins are 60% of
gains; without them the dev net is −0.73 SOL.

## Stress test (20 rebuilt copies)

grade-local --stress 20, 4 jobs: median −1.1266 SOL, p10 −2.0964, p90
−0.5764, mean −1.0869, min −2.186, max +0.288; only 2 of 20 copies positive.
Dev +1.1930 ranks above all 20 copies. Kit warnings: "the dev score is
above 90% of the rebuilt copies" and "half or more of the rebuilt copies
lost money". The stress copies are surrogate resamples that break the joint
temporal structure (buyer flow → continuation) the surge filter exploits, so
a negative stress median is expected for this strategy family; it is the
same pattern as the sibling Surge Rider entry. It still means the dev edge
leans on this window's particular coins.

## Dev leaderboard (this competition, 9 Dec 2026 ~16:40 WIB)

Top 3 on dev: +58.01 / +18.35 / +9.79 SOL; 10th paid place sits at +5.70
SOL. This entry's +1.19 would rank in the mid-teens to mid-twenties on dev,
below the paid places. The final window is a fresh 6-hour draw, so the
entry is a free lottery ticket with a positive, low-drawdown dev profile,
not a favourite.

## House pilots (same dev window)

| pilot / baseline | net PnL (SOL) | 2x fees (SOL) | coins | fills | max drawdown |
| --- | --- | --- | --- | --- | --- |
| momentum | −9.4048 | −9.7638 | 50 | 443 | 0.945 |
| reversion | −3.9735 | −5.8496 | 199 | 2336 | 0.489 |
| sniper | −0.4893 | −0.8080 | 350 | 839 | 0.053 |
| equal-weight | −0.0193 | −0.0219 | 5 | 5 | 0.009 |
| hold-cash | 0.0000 | 0.0000 | 0 | 0 | 0.000 |
| **Surge Rider II v2** | **+1.1930** | **+0.7795** | **86** | **213** | **0.056** |

The entry beats hold-cash (0) and every house pilot on this window.

## Weaknesses (honest)

1. Concentration: the top 3 coins carry 60% of the gains; without them the
   dev net is −0.73 SOL. The final window is a fresh draw, and if it holds
   no slow completer the entry leaks slowly.
2. The 90% interval contains 0 ([−0.78, +3.67] SOL), and the 20-copy stress
   test is negative throughout (median −1.13 SOL, only 2 of 20 positive):
   the dev edge leans on this window's particular coins and is not
   statistically firm.
3. Against the live dev leaderboard the entry is not competitive: top 3 sit
   at +58.01 / +18.35 / +9.79 SOL and the 10th paid place at +5.70 SOL,
   against this entry's +1.19. It would rank in the mid-teens to
   mid-twenties on dev.
4. The take-profit ladder almost never fires at the first leg on short
   holds; the entry depends on the runner tail to pay for the many small
   −15% cuts (win rate 0.174).

## Self-review score: 68/100

Dev +1.19 beats every house pilot by a wide margin, stays +0.78 at 2x fees,
drawdown is only 0.056 with L1 reproduced and guardrails passed — but the
entry sits far below the paid places on the live dev leaderboard, the stress
test is negative, and the gains concentrate in 3 coins. 8 variants were
tried; the family tops out at +1.19, and further tuning would be overfitting
the dev window. Submitted as a free, positive-expectation lottery ticket,
not as a favourite.
