# Requirements Changelog

All notable changes to Vision, Features, and Increment scope.

Uses semantic versioning (vX.Y):

- Major (X): Significant Vision changes
- Minor (Y): Feature additions/changes, Increment scope changes

---

## [v0.1] - 2025-11-30

### Added — Phase 1: Initial Vision Drafted

- **Problem Statement**: Information overload for beginning investors
- **Goals**: AI chatbot for portfolio analysis, recommendations, and monitoring
- **Non-Goals**: No trade execution, no guarantees, no margin trading, no crypto (V1), USD only
- **Target Users**: Beginner, Intermediate, Expert investors (V1); Financial Consultant (Future)
- **User Scenarios**: US-1 through US-9 covering portfolio setup, analysis, recommendations, alerts, transactions
- **Risk Profile**: Investment horizon, risk tolerance (3 levels), sector/region preferences, special focus
- **Portfolio Structure**: Holdings (ticker, date, price, qty, currency, target price, alert levels, comments) + cash
- **Analysis Types**: Fundamental, News, Portfolio, Technical (Premium)
- **Alert Triggers**: Price movement, volatility, news, target price, earnings, SEC filings
- **Alert Delivery**: Email (V1); Telegram, push (Future)
- **Multi-user Model**: Single user/portfolio (V1); Multiple portfolios (Future); Enterprise (Future)
- **Authentication**: Required (mechanism TBD)

### Data Sources

- **Standard Tier**: Financial Datasets MCP — fundamentals, SEC filings, news, prices
- **Premium Tier**: Alpha Vantage MCP — 50+ technical indicators, sentiment, earnings calendar, economic indicators
- **Premium Tier**: TradingView MCP — real-time screeners, Bollinger intelligence, pattern recognition, volume analysis

### Technical Decisions

- Interface: Conversational chat agent (V1)
- Language: English
- Currency: USD only (V1)
- Markets: US stocks (NASDAQ, NYSE)
- Storage: Database (technology TBD)

### Q&A Log

- 33 questions documented with decisions
- 2 open questions deferred (OQ1: benchmarks, OQ2: conversation history retention)
