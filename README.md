<p><img src="docs/portfolio-banner.svg" width="100%" alt="Stock Market Analysis — project notes in Ethan Chang's portfolio visual style"></p>

# Stock Research API
**TypeScript · Express · Market data · Explainable screening**

A stock research service with a browser interface, technical dip signals, fundamental checks, and news sentiment. The current implementation serves the UI from [public/index.html](public/index.html) and the API under `/api/v1`.

## Request flow

```mermaid
flowchart LR
    UI["Browser / API client"] --> API["Express routes"]
    API --> Cache["In-memory TTL cache"]
    Cache --> Providers["Market and news providers"]
    API --> Rules["Dip + fundamental scoring"]
    API --> Sentiment["Optional NLP analysis"]
```

- **Technical signals:** recent-high drawdown, SMA20/SMA50, RSI, and a headline keyword check.
- **Fundamentals:** P/E, PEG, ROE, P/B, and debt-to-equity checks; results report missing data.
- **News sentiment:** optional Hugging Face/FinBERT integration with a finance-lexicon fallback.
- **Discovery:** candidate scanning with bounded concurrency and cached responses.

## Start locally

```bash
git clone https://github.com/ch4ngs4n1ty/Stock-Market-Analysis.git
cd Stock-Market-Analysis
npm ci
cp .env.example .env
```

Configure keys in your local `.env` using the comments in [.env.example](.env.example):

| Variable | Purpose |
| --- | --- |
| `FINNHUB_API_KEY` | Quotes and company news |
| `FMP_API_KEY` | Fundamentals and discovery |
| `ALPHA_VANTAGE_API_KEY` | Optional historical-candle fallback |
| `HUGGINGFACE_API_KEY` | Optional hosted sentiment model |
| `PORT` | HTTP port; defaults to 3000 |

```bash
npm run dev
```

Open **http://localhost:3000/**. For a compiled build:

```bash
npm run build
npm start
```

## API examples

```bash
curl http://localhost:3000/api/v1/health
curl http://localhost:3000/api/v1/dip/AAPL
curl http://localhost:3000/api/v1/stock/AAPL
curl http://localhost:3000/api/v1/nlp/AAPL
```

See [src/routes.ts](src/routes.ts) for the complete route definitions and response assembly. Provider availability, access plans, and rate limits affect the returned data; inspect warning and missing-data fields.

## Interpreting the scores

The technical dip component awards up to 100 points:

| Rule | Points |
| --- | ---: |
| Drawdown from the recent high exceeds 5% | 30 |
| Current price exceeds SMA50 | 25 |
| RSI is below 35 | 20 |
| No flagged bad-news keyword | 25 |

Technical labels are `GOOD DIP` (75+), `WATCH` (50+), and `AVOID` (below 50). Fundamentals are scored separately as a percentage of available checks. The combined score weights technical and fundamental percentages equally. Missing fundamental data can therefore change how a score should be interpreted.

[Scoring implementation](src/scorer.ts) · [Sentiment implementation](src/nlpScorer.ts)

## Repository guide

| Path | Role |
| --- | --- |
| [src/app.ts](src/app.ts) | HTTP middleware, static UI, and server startup |
| [src/routes.ts](src/routes.ts) | Analysis endpoints and orchestration |
| [src/cache.ts](src/cache.ts) | In-memory response cache |
| [src/scorer.ts](src/scorer.ts) | Technical and fundamental scoring |
| [src/finnhub.ts](src/finnhub.ts), [src/fmp.ts](src/fmp.ts), [src/alphavantage.ts](src/alphavantage.ts), [src/yahoo.ts](src/yahoo.ts) | Provider adapters |
| [tests/unit](tests/unit/) | Historical test sources |

## Current boundaries

The current package has no `npm test` script or Jest dependency; the historical test files are not a configured runnable suite. Use `npm run build` for the available TypeScript check.

Docker, PostgreSQL migrations, and Redis configuration remain in the repository, but the current Express runtime uses in-memory caching and does not require PostgreSQL or Redis. The local Node workflow above matches the current package.

Scores and labels are research heuristics, not validated return predictions or investment recommendations. Provider failures and simplistic news rules can materially affect results.
