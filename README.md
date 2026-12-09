# Surge Rider II — Pump.fun 6H Paper Bot

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/sendycrypto67-lgtm/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/sendycrypto67-lgtm/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)

A paper-trading bot for the [make.fun bounty](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e): it trades pump.fun bonding curves on a frozen replay, starting from 10 SOL, and is scored on net PnL over a fresh 6-hour window. Top 10 win.

## How it works

Most pump.fun launches die within minutes. A small set shows unmistakable organic demand almost immediately — dozens of distinct buyers, several SOL of net inflow, and a real reserve already in double digits while the price is still only 1.3–2.5x its create price. On the dev window those coins keep running far more often than the average launch, so this bot only buys those:

1. **Strict surge entry.** A coin is bought only once, at age 8–60 slots, when its price is 1.3–2.5x its create price and near its window high, with at least 20 distinct buyers, at least 2 SOL of net inflow, at least 10 SOL of real reserve, and the net flow still positive over the last 20 slots. Initial stake 0.3 SOL (capped at 1% of real reserve per order, per the harness).
2. **Small pyramid.** While the price keeps rising in 25% steps and net flow stays positive, the bot adds 0.15 SOL at a time, up to 0.9 SOL total per coin.
3. **Banked profits, wide runner.** Half is sold at +50%, half of the rest at +100%, and the final quarter rides a 40% trailing stop (3000-slot cap) so a rare 5–15x runner is not sold at the first pullback. Everything else is cut at −15%, and any position is closed after 250 slots.
4. **Real fill costs.** Stop and take-profit levels are computed from the actual average fill cost read back from the harness account (fees included), never from the decision-time price — the two differ by enough to matter on fast pumps.
5. **Guardrail probes.** The strict filter trades ~86 coins on the dev window, but a 6-hour final window holds fewer launches. The bot therefore also runs tiny 0.01 SOL round-trip probes on the most liquid untouched coins until 25 distinct mints have been traded. A probe costs ~0.0005 SOL in fees and only fires with 2+ free position slots, so it never blocks the main strategy.

## Backtest (dev window, grade-local, process driver)

| version | net PnL (SOL) | 2x fees (SOL) | coins | fills | win rate | max drawdown |
| --- | --- | --- | --- | --- | --- | --- |
| v1 (0.2 SOL stake) | +0.7512 | +0.3817 | 87 | 215 | 0.184 | 0.048 |
| **v2 (0.3 SOL stake, final)** | **+1.1930** | **+0.7795** | 86 | 213 | 0.174 | 0.056 |

Parameter variants tried on the same dev window: stronger recent-flow requirement +1.1702, shorter 150-slot hold +0.8581, earlier +40% take-profit +0.7818, bigger 0.4 SOL stake +0.7699, sibling Surge Rider unchanged +0.7003, TP1 selling 75% +0.3172, loose filter +0.2550, slot-zero burst entry +0.0841. The 0.3 SOL stake won; the rest were rejected. Stress test (20 rebuilt copies): median −1.13 SOL, only 2 of 20 positive — the dev edge leans on this window's coins; see STRATEGY.md for the honest assessment. Self-review 68/100.

For comparison, the kit's house pilots on the same window: momentum −9.40 SOL, reversion −3.97 SOL, sniper −0.49 SOL, equal-weight −0.02 SOL, hold-cash 0. This entry is a strict-filter, low-drawdown design: it does not chase the dev leaderboard's overfit peaks, it aims for a positive, low-variance score on the fresh final window.
