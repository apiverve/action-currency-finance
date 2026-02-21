# APIVerve Currency &amp; Finance Action

> Get exchange rates, crypto prices, and financial data

> **Beta Release** - This action is in beta. We'd love your feedback! [Open an issue](https://github.com/apiverve/action-currency-finance/issues) if you encounter any problems.

[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-Currency &amp; Finance-blue?logo=github)](https://github.com/marketplace/actions/apiverve-currency-finance)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**[Browse All APIs](https://apiverve.com/marketplace?utm_source=github&utm_medium=action&utm_campaign=currency-finance)** | **[Get Free API Key](https://dashboard.apiverve.com/signup?utm_source=github&utm_medium=action&utm_campaign=currency-finance)** | **[Documentation](https://docs.apiverve.com?utm_source=github&utm_medium=action&utm_campaign=currency-finance)**

---

## What does this action do?

This action provides access to APIVerve's Currency &amp; Finance APIs directly in your GitHub workflows:

- Get current exchange rates
- Convert between currencies
- Track cryptocurrency prices
- Monitor precious metal prices

### Available APIs

| API | Description |
|-----|-------------|
| `exchangerate` | Exchange Rate is a simple tool for getting the current exchange rate between two currencies. It returns the current exchange rate. |
| `currencyconverter` | Currency Converter is a simple tool for converting currency rates. It returns the converted currency rate based on the amount and currency provided. |
| `bitcoinprice` | bitcoinprice API |
| `ethereumprice` | ethereumprice API |
| `goldprice` | Gold Price is a simple tool for getting the current price of gold. It returns the current price of gold in any currency and in various units. |
| `silverprice` | Silver Price is a simple tool for getting the current price of silver. It returns the current price of silver in any currency and in various units. |

---

## Quick Start

```yaml
- name: Currency &amp; Finance
  uses: apiverve/action-currency-finance@v1
  with:
    api_key: ${{ secrets.APIVERVE_KEY }}
    api: exchangerate
    params: '{&quot;base&quot;: &quot;USD&quot;, &quot;target&quot;: &quot;EUR&quot;}'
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
- name: Currency &amp; Finance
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
| `api` | API to use: `exchangerate`, `currencyconverter`, `bitcoinprice`, `ethereumprice`, `goldprice`, `silverprice` | No | `exchangerate` |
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
    params: '{&quot;base&quot;: &quot;USD&quot;, &quot;target&quot;: &quot;EUR&quot;}'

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
    api: bitcoinprice
    params: '{}'

- name: Use result
  run: echo "Result: ${{ steps.currency-finance-1.outputs.data }}"
```


---

## Full Workflow Example

```yaml
name: Currency &amp; Finance Workflow

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  currency-finance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run Currency &amp; Finance
        id: result
        uses: apiverve/action-currency-finance@v1
        with:
          api_key: ${{ secrets.APIVERVE_KEY }}
          api: exchangerate
          params: '{&quot;base&quot;: &quot;USD&quot;, &quot;target&quot;: &quot;EUR&quot;}'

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
