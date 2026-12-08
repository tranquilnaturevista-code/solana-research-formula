# Solana Research Formula

[![The Daily Solana Research Formula](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![Rank](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/tranquilnaturevista-code/solana-research-formula/rank.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![Reward](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/tranquilnaturevista-code/solana-research-formula/reward.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f)

Entry for the [make.fun bounty "The Daily Solana Research Formula"](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f) ($2 pool, free to enter). One ordered daily Solana research and alerting workflow — named data sources, concrete flag thresholds, alert routing with dedupe/cooldown, and fail-loud handling of stale or missing data — judged head to head in blind rounds.

## The formula

`main.py` writes this text to `/output/entry.txt`, and nothing else:

> 06:00 UTC cron daily: 1) Birdeye/Jupiter price+DEX vol, Helius whale swaps/mints, Dune actives/fees/stablecoin inflow, LunarCrush social to Postgres. 2) Z-score vs 30d; flag |SOL|>=4%/1h, DEX vol >=2x 7d median, whale netflow >$2M/h, new token >$100k liq + >500 holders/1h. 3) LLM briefs flagged rows, cites source+time; act only on 2 confirming signals; log outcome next run. P1 Telegram+PagerDuty, P2 digest 4x/day; dedupe token+signal hash, 6h cooldown, suppress <$25k liq. Cache 5m, backoff+jitter on rate limits, retry x3; stale/missing=no-data alert, never guess; cap cost $1/day.

The text sits inside the 1-600 character UTF-8 gate with no trailing newline; the exact count is printed by the program and recorded in the build report.

## Run

```sh
python3 main.py   # writes /output/entry.txt (or $MAKEFUN_OUTPUT_DIR/entry.txt)
```

Nothing to install and no network access. The program validates the text against the gate (length, single line, non-whitespace) before writing, then reads the file back to confirm an exact match.
