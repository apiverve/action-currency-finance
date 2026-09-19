# APIVerve Currency & Finance Action

> Get exchange rates, crypto prices, and financial data

[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-Currency_%26_Finance-blue?logo=github)](https://github.com/apiverve/action-currency-finance)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**[Browse All APIs](https://apiverve.com/marketplace?utm_source=github&utm_medium=action&utm_campaign=currency-finance)** | **[Get Free API Key](https://dashboard.apiverve.com/signup?utm_source=github&utm_medium=action&utm_campaign=currency-finance)** | **[Documentation](https://docs.apiverve.com?utm_source=github&utm_medium=action&utm_campaign=currency-finance)**

---

## What does this action do?

This action provides access to APIVerve's Currency & Finance APIs directly in your GitHub workflows:

- Get current exchange rates
- Convert between currencies
- Track cryptocurrency prices
- Monitor precious metal prices

### Available APIs

| API | Description |
|-----|-------------|
| `exchangerate` | Exchange Rate looks up the conversion rate between two currency codes. It returns the current exchange rate and last-updated timestamp across 170+ supported currencies; paid plans add the inverse rate. |
| `currencyconverter` | Currency Converter calculates foreign exchange conversions across 170+ currencies using real-time rates. Pass an amount with source and target currency codes to receive the converted total, exchange rate, and 24-hour trend direction. |
| `bitcoin` | Bitcoin Price fetches the current Bitcoin price, recent movement direction, and update timestamps in USD. Paid plans can quote across 172 currencies and add 24-hour volume, market cap, and hourly history. |
| `ethereum` | Ethereum Price tracks the spot price and movement direction of Ethereum in US dollars. Paid plans add conversion into 172 currencies, 24-hour trading volume, market capitalization, and hourly price snapshots. |
| `goldprice` | Gold Price fetches real-time spot gold prices per troy ounce, gram, and kilogram. Each response includes the price update timestamp, 24-hour price change, and market direction, while paid plans add custom currencies and hourly history. |
| `silverprice` | Silver Price quotes spot silver prices per troy ounce, gram, and kilogram in US dollars, including 24-hour price change and trend direction. Paid plans can request quotes across 172 currencies, 24-hour high and low ranges, and hourly price snapshots. |

---

## Quick Start

```yaml
- name: Currency & Finance
  uses: apiverve/action-currency-finance@v1
  with:
    api_key: ${{ secrets.APIVERVE_KEY }}
    api: exchangerate
    params: '{"currency1": "USD", "currency2": "EUR"}'
```

---

## Setup

### 1. Get Your API Key

Sign up for a free account at [dashboard.apiverve.com/signup](https://dashboard.apiverve.com/signup?utm_source=github&utm_medium=action&utm_campaign=currency-finance) and create an API key.

### 2. Add Secret to Repository

Go to your repository **Settings** → **Secrets and variables** → **Actions** → **New repository secret**

- Name: `APIVERVE_KEY`
- Value: Your API key from the dashboard

### 3. Use in Workflow

```yaml
- name: Currency & Finance
  uses: apiverve/action-currency-finance@v1
  with:
    api_key: ${{ secrets.APIVERVE_KEY }}
    api: exchangerate
    params: '{"your": "parameters"}'
```

---

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `api_key` | Your APIVerve API key (or set `APIVERVE_API_KEY` env var) | Yes* | - |
| `api` | API to use: `exchangerate`, `currencyconverter`, `bitcoin`, `ethereum`, `goldprice`, `silverprice` | No | `exchangerate` |
| `params` | JSON parameters for the API | No | `{}` |
| `output_file` | Path to save binary output (images, PDFs) | No | - |
| `format` | Response format: `json`, `yaml`, or `xml` | No | `json` |
| `fail_on_error` | Fail workflow if API returns error | No | `true` |
*\*API key is required but can be provided via input OR `APIVERVE_API_KEY` / `APIVERVE_KEY` environment variable.*

## Outputs

| Output | Description |
|--------|-------------|
| `result` | Full API response as JSON |
| `data` | The `data` field from response as JSON |
| `status` | API status (`ok` or `error`) |
| `file` | Path to downloaded file (if `output_file` was used) |
---

## Examples

### Exchange Rate

Get current exchange rates

```yaml
- name: Exchange Rate
  id: currency-finance-0
  uses: apiverve/action-currency-finance@v1
  with:
    api_key: ${{ secrets.APIVERVE_KEY }}
    api: exchangerate
    params: '{"currency1": "USD", "currency2": "EUR"}'

- name: Use result
  run: echo "Result: ${{ steps.currency-finance-0.outputs.data }}"
```

### Bitcoin Price

Get current Bitcoin price

```yaml
- name: Bitcoin Price
  id: currency-finance-1
  uses: apiverve/action-currency-finance@v1
  with:
    api_key: ${{ secrets.APIVERVE_KEY }}
    api: bitcoin
    params: '{"currency": "USD"}'

- name: Use result
  run: echo "Result: ${{ steps.currency-finance-1.outputs.data }}"
```


---

## Full Workflow Example

```yaml
name: Currency & Finance Workflow

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  currency-finance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run Currency & Finance
        id: result
        uses: apiverve/action-currency-finance@v1
        with:
          api_key: ${{ secrets.APIVERVE_KEY }}
          api: exchangerate
          params: '{"currency1": "USD", "currency2": "EUR"}'

      - name: Show result
        run: |
          echo "Status: ${{ steps.result.outputs.status }}"
          echo "Data: ${{ steps.result.outputs.data }}"
```

---

## Related Actions

Looking for more APIVerve actions?

- [apiverve/action](https://github.com/apiverve/action) - Generic action for all 350+ APIs
- [apiverve/action-release-assets](https://github.com/apiverve/action-release-assets) - Generate QR codes, barcodes, and badges for your GitHub releases
- [apiverve/action-visual-testing](https://github.com/apiverve/action-visual-testing) - Capture screenshots and generate PDFs for visual regression testing and documentation
- [apiverve/action-dns-monitor](https://github.com/apiverve/action-dns-monitor) - Verify DNS configuration, check propagation, and validate DNSSEC after deployments

**[Browse all APIVerve Actions →](https://github.com/marketplace?query=apiverve)**

---

## Pricing

- **Free tier** - Get started with generous free limits
- **Pro plans** - Higher rate limits and priority support for production use

Check out [pricing details](https://apiverve.com/pricing?utm_source=github&utm_medium=action&utm_campaign=currency-finance).

---

## Resources

- **API Documentation**: [docs.apiverve.com](https://docs.apiverve.com?utm_source=github&utm_medium=action&utm_campaign=currency-finance)
- **API Marketplace**: [apiverve.com/marketplace](https://apiverve.com/marketplace?utm_source=github&utm_medium=action&utm_campaign=currency-finance)
- **Issues & Support**: [GitHub Issues](https://github.com/apiverve/action-currency-finance/issues)
- **Email**: support@apiverve.com

---

## License

MIT - see [LICENSE](LICENSE)

---

Built by [APIVerve](https://apiverve.com?utm_source=github&utm_medium=action&utm_campaign=currency-finance) - 350+ APIs for developers
