# DEX Swapper AUTO

DEX Swapper AUTO watches the difference between the price of DNX on decentralised exchanges and on MEXC. When DNX sells for more on the DEX, it can be swapped to USDC by hand or by the app itself. It builds on [DEX Swapper](https://github.com/logicencoder/dex-swapper-overview), which has only manual swaps.

## Tech stack

| Layer | Technologies |
|---|---|
| Application | Python, FastAPI, Web3.py, WebSocket |
| Quotes | 1inch, Uniswap V3 |
| Market data | MEXC |
| History | SQLite |
| Interface | JavaScript, HTML, CSS |

## Arbitrage table

This is the main thing on the screen. Every row is one amount of DNX with its selling price on the DEX, the price on MEXC and the profit in percent, and the numbers change live. The balances of the wallet, the gas and the state of the connections are next to it.

## Manual swaps

You pick an amount from the table, get a quote and confirm the swap. The amount, slippage and gas are in the Trading settings, and the source of the quote can be chosen or left on automatic. When one of the sources does not answer, the app says so. Addresses used often are saved in the Addresses tab.

## Auto-Swap

Auto-Swap sells without you when the profit is higher than the limit you set. It can also run only as a trial: it does everything the same way, writes down what it would have done and sends nothing. The list of the last attempts shows how each of them ended.

## Token allowances

A decentralised exchange may take a token from the wallet only when you allow it. The Approver tab shows these allowances next to the balances, and a new one is given there.

## Swap history

Swap History keeps every swap with its result and adds up the profit and loss.

## Appearance

The fonts, the size of the panels, the spacing, the Auto-Swap banner and what is shown can be changed in the Appearance and Display tabs. One button puts everything back as it was.

---

Private implementation: [dex-swapper-auto](https://github.com/logicencoder/dex-swapper-auto)

Related product: [DEX Swapper](https://github.com/logicencoder/dex-swapper-overview). See [REPOS.md](REPOS.md) for repository links.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
