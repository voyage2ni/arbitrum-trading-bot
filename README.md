# Arbitrum Trading Bot

Arbitrum Trading Bot is an offline-first, scriptable release for arbitrum trading bot workflows. It focuses on strategy execution, order routing, and backtesting hooks with no network calls.

## Download

[Windows](../../releases/latest/download/arbitrum-trading-win-x64.zip) · [macOS](../../releases/latest/download/arbitrum-trading-macos-universal.zip) · [Linux](../../releases/latest/download/arbitrum-trading-linux-x86_64.tar.gz)

Checksums for all archives are listed in [SHA256SUMS.txt](SHA256SUMS.txt).

## Usage

<img src="screenshots/arbitrum-trading-windows-b53ce4.jpg" width="750" alt="arbitrum-trading Windows">

<details><summary>More screenshots</summary>

<img src="screenshots/arbitrum-trading-linux-5f8ea0.png" width="530" alt="arbitrum-trading Linux">

<img src="screenshots/arbitrum-trading-macos-c29c1d.webp" width="560" alt="arbitrum-trading macOS">

</details>

Prepare a strategy input, choose routing rules, and run the local executor or a backtest to inspect order decisions.

```bash
./arbitrum-trading backtest --strategy strategy.json --data candles.csv
```

Review every planned action against current conditions before connecting a live adapter. Per-step logs capture decisions and timing details for later inspection.

## Output

The result summarizes executed strategy steps, routed orders, fills recorded in backtests, and timing diagnostics.

![arbitrum-trading output summary](screenshots/arbitrum-trading-view1-e9770d.jpg)

Keep input files and output reports together so scenarios are easy to reproduce. Extract the archive and review sample strategy inputs before the first run.

## Limitations

The tool does not connect to live venues or submit orders; all strategy execution and routing are local simulations for evaluation.

Local validation checks strategy fields, order limits, and required input files. Export reports as JSON when another script needs to consume the results.

## License

Released under the MIT license. See [LICENSE](LICENSE).
