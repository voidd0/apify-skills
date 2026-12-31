# Stock quotes, exchange rates and crypto market data: Actor index

Every Actor below is public on the Apify Store. The example input is the one on its Store page, run every day by Apify's own test; output fields are the Actor's overview columns.

## Yahoo Finance Scraper: Options Chain, Historical Prices

- Actor ID: `v0iddo/yahoo-finance-scraper`
- Store page: https://apify.com/v0iddo/yahoo-finance-scraper
- Price: $0.43 per 1,000 results, nothing per run

Yahoo Finance scraper for stocks, ETFs, crypto and currencies: quotes, historical prices with dividends, options chains with calls, puts and greeks, income statement, balance sheet and cash flow, analyst estimates, price targets, upgrades, institutional holders, news and stock lists.

Example input:

```json
{
  "tickers": [
    "AAPL",
    "MSFT",
    "NVDA",
    "AMZN",
    "GOOGL",
    "META",
    "TSLA",
    "SPY",
    "QQQ",
    "^GSPC",
    "BTC-USD",
    "EURUSD=X"
  ],
  "maxItems": 100
}
```

Output fields: `symbol`, `name`, `quoteType`, `price`, `currency`, `changePercent`, `dayLow`, `dayHigh`, `volume`, `marketCap`, `trailingPE`, `fiftyTwoWeekLow`, `fiftyTwoWeekHigh`, `regularMarketTime`, `url`

## Currency Exchange Rates (ECB)

- Actor ID: `v0iddo/currency-exchange-rates`
- Store page: https://apify.com/v0iddo/currency-exchange-rates
- Price: $2.98 per 1,000 results, nothing per run

Latest and historical euro foreign exchange reference rates from the European Central Bank, with conversion between any two of its currencies.

Example input:

```json
{
  "op": "convert",
  "amount": "100",
  "from": "EUR",
  "to": "USD",
  "date": "2026-01-02"
}
```

Output fields: `index`, `amount`, `from`, `to`, `rate`, `result`, `date_used`, `source`

## DefiLlama Scraper: Protocol TVL by Chain and Category

- Actor ID: `v0iddo/defillama-protocols-snapshot`
- Store page: https://apify.com/v0iddo/defillama-protocols-snapshot
- Price: $0.10 per 1,000 results, nothing per run

Snapshot every DefiLlama-tracked protocol filtered by chain, category, and TVL range.

Example input:

```json
{
  "chains": [
    "Ethereum"
  ]
}
```

Output fields: `snapshotAt`, `id`, `slug`, `name`, `symbol`, `category`, `chain`, `allChains`, `url`, `description`, `logo`, `audits`
