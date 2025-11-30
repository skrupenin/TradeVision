# TradeVision Requirements

## Version

v0.1 (see CHANGELOG.md for history)

---

## Vision

### Problem Statement

Beginning investors face significant challenges when trying to make informed investment decisions:

- **Information overload**: News, company reports, charts, expert opinions — all scattered across multiple sources
- **Cognitive burden**: Analyzing and synthesizing diverse financial information requires expertise and time
- **Lack of personalized guidance**: Generic advice doesn't account for individual risk tolerance or investment goals
- **Portfolio monitoring complexity**: Tracking portfolio performance and knowing when to act is overwhelming for beginners

### Goals

Build TradeVision — an AI-powered conversational agent (chatbot) that:
1. **Simplifies investment analysis** by synthesizing news, company reports, and market data
2. **Provides personalized recommendations** based on user's risk profile, investment horizon, and preferences
3. **Helps build and manage portfolios** with actionable suggestions
4. **Monitors portfolios proactively** and alerts users about significant events
5. **Remembers user preferences** to avoid repetitive questions about strategy and risk tolerance

### Non-Goals

The system will **NOT**:
- Execute trades or place orders with brokers
- Provide guaranteed predictions or financial guarantees
- Support margin trading (initially)
- Replace professional financial advisors for complex financial planning
- Provide real-time trading signals for day trading
- Support cryptocurrency trading (V1)
- Provide multi-currency portfolio views (V1 — USD only)

**Disclaimer:** The system will display appropriate disclaimers that recommendations are not professional financial advice.

### Target Users

| Persona | Description | Primary Need | Version |
|---------|-------------|--------------|--------|
| **Beginner Investor** | Little experience, overwhelmed by information | Guidance on building first portfolio, understanding basics | V1 |
| **Intermediate Investor** | Some experience, wants to optimize | Portfolio analysis, sector recommendations, risk assessment | V1 |
| **Expert Investor** | Experienced, time-constrained | Automated monitoring, alerts on significant events | V1 |
| **Financial Consultant** | Professional helping clients | Reduce cognitive load, quick analysis of multiple portfolios | Future |

**Multi-user & Portfolio Model:**
- **V1:** Single user, single portfolio
- **Future:** Single user, multiple named portfolios
- **Enterprise (future):** Users/roles with ability to observe portfolios of other users

**Authentication:** Users will authenticate (mechanism TBD).

### User Scenarios

**US-1: Initial Portfolio Setup**
> As a beginner investor, I want to tell the agent about my current holdings and investment preferences, so that it can provide personalized advice.

Flow:
1. User starts conversation with TradeVision
2. Agent asks about investment horizon, risk tolerance, sector preferences
3. User provides portfolio holdings (required: ticker, purchase date, purchase price, quantity; optional: target price, alert levels, comments)
4. Agent confirms understanding and stores the profile
5. Agent may suggest target prices and alert levels for holdings

**US-2: Portfolio Analysis**
> As an investor, I want to get an analysis of my portfolio's health, so that I can understand my current position and risks.

Flow:
1. User asks "How is my portfolio doing?"
2. Agent analyzes holdings using fundamental data and news
3. Agent provides summary: performance, risk assessment, sector allocation
4. Agent highlights any concerns or opportunities

**US-3: Investment Recommendation**
> As an investor, I want to receive recommendations aligned with my strategy, so that I can make informed decisions.

Flow:
1. User asks "What should I do with stock X?" or "Where should I invest $1000?"
2. Agent analyzes based on user's risk profile and current market conditions
3. Agent provides recommendation with rationale (not guarantees)
4. User decides whether to act

**US-4: Proactive Alert**
> As an investor, I want to be notified when something significant happens to my holdings, so that I don't miss important events.

Flow:
1. Agent performs daily background analysis of user's portfolio
2. Agent detects unusual event (price drop, volatility spike, major news)
3. Agent sends alert to user with context and suggested action
4. User reviews and decides

**US-5: Exit or Rebalance Suggestion**
> As an investor, I want suggestions on when to exit a position or rebalance, so that I can optimize my returns.

Flow:
1. Agent identifies stock reaching target price or deviating from strategy
2. Agent suggests: "Consider taking profits on X" or "Stock Y no longer fits your risk profile"
3. User reviews rationale and makes decision

**US-6: Record Stock Purchase**
> As an investor, I want to inform the agent about stocks I purchased, so that my portfolio stays up-to-date.

Flow:
1. User tells agent: "I bought 10 shares of AAPL at $150 on 2025-11-28"
2. Agent confirms the transaction details
3. Agent updates portfolio and recalculates metrics
4. Agent may provide initial analysis of the new holding

**US-7: Record Stock Sale**
> As an investor, I want to inform the agent about stocks I sold, so that my portfolio reflects current holdings.

Flow:
1. User tells agent: "I sold 5 shares of MSFT at $420 on 2025-11-29" (user specifies which position/lot)
2. Agent confirms the transaction and calculates realized gain/loss
3. Agent updates portfolio
4. Agent may comment on the outcome (profit/loss, timing)

**US-8: Import Current Portfolio**
> As an investor, I want to share my entire current portfolio at once, so that I don't have to enter each position manually.

Flow:
1. User pastes portfolio data in chat (V1) OR uploads a file — CSV (future)
2. Agent parses: ticker, purchase date, purchase price, quantity, target price, alert levels, optional comments
3. Agent confirms understanding and asks for clarifications if needed
4. Agent stores the portfolio and provides initial overview

**US-9: Update Available Cash**
> As an investor, I want to inform the agent about my available cash balance, so that recommendations account for my buying power.

Flow:
1. User tells agent: "I have $5,000 available in my brokerage account"
2. Agent updates the cash position in portfolio
3. Agent factors available cash into future recommendations

### Core Business Logic

#### Risk Profile Components

- **Investment Horizon**: Short-term (< 1.5 years) | Long-term (≥ 1.5 years)
- **Risk Tolerance**: Conservative | Moderate | Aggressive
- **Sector Preferences**: User-specified sectors/industries to focus on or avoid
- **Regional Preferences**: Markets/regions of interest
- **Special Focus**: e.g., undervalued stocks, dividend stocks, growth stocks

#### Portfolio Structure

A portfolio consists of:

| Element | Description |
|---------|-------------|
| **Stock Holdings** | Ticker, purchase date, purchase price, quantity, currency (technical field, USD default), target price, alert price levels, optional comments |
| **Available Cash** | Cash balance available at broker for new purchases (USD) |

#### Analysis Types
1. **Fundamental Analysis**
   - Company financials (balance sheet, income statement, cash flow)
   - Financial metrics (P/E, P/B, debt ratios, etc.)
   - SEC filings analysis (10-K, 10-Q, 8-K)
   
2. **News Analysis**
   - Company-specific news
   - Sector/industry news (aggregated from tickers in sector)
   - Market-moving events (via index ETF monitoring: SPY, QQQ)

3. **Portfolio Analysis**
   - Sector allocation
   - Risk concentration
   - Performance vs benchmarks
   - Alignment with user's risk profile

4. **Technical Analysis** (future, with Alpha Vantage)
   - Price trends
   - Support/resistance levels
   - Technical indicators

#### Alert Triggers (Unusual Events)
- Price movement beyond threshold (e.g., >5% daily change)
- Unusual volatility
- Major news about holding
- Target price reached
- Alert price levels reached
- Risk profile violation (holding no longer matches strategy)
- Earnings announcements
- SEC filings

#### Alert Delivery Channels
- **V1:** Email
- **Future:** Telegram chat, push notifications (native apps)

### Technical Decisions

#### Data Sources

| Source | Tier | Provides |
|--------|------|----------|
| [Financial Datasets (MCP)](https://financialdatasets.ai/) | Standard | Balance sheet, income statement, cash flow, financial metrics (P/E, P/B, etc.), SEC filings (10-K, 10-Q, 8-K), company news, stock prices (current & historical), company facts (sector, industry, market cap), segmented revenues |
| [Alpha Vantage (MCP)](https://mcp.alphavantage.co/) | Premium | See Premium Analytics — Alpha Vantage table below |
| [TradingView MCP](https://github.com/atilaahmettaner/tradingview-mcp) | Premium | See Premium Analytics — TradingView table below |

**Data Source Limitations (Financial Datasets MCP — Standard Tier):**

- No sector-wide news — only per-ticker; agent will aggregate from multiple tickers
- No market-wide events feed — agent can monitor index ETFs (SPY, QQQ) as proxy
- No technical indicators — available in Premium tier
- No news sentiment analysis — available in Premium tier
- No real-time streaming — daily snapshots only (acceptable for V1)

#### Premium Analytics — Alpha Vantage (Higher Tier Option)

| Category | Capabilities | Value for Users |
|----------|-------------|-----------------|
| **Technical Indicators** | SMA, EMA, WMA, DEMA, TEMA, MACD, RSI, STOCH, BBANDS, ADX, ATR, OBV, VWAP, and 40+ more | Chart pattern analysis, entry/exit signals, trend identification |
| **News & Sentiment** | NEWS_SENTIMENT with sentiment scores, EARNINGS_CALL_TRANSCRIPT | AI-analyzed news impact, earnings call insights |
| **Market Intelligence** | TOP_GAINERS_LOSERS, INSIDER_TRANSACTIONS | Market momentum, insider activity signals |
| **Earnings & Events** | EARNINGS_CALENDAR, IPO_CALENDAR, EARNINGS data | Proactive alerts before market-moving events |
| **Economic Context** | REAL_GDP, CPI, INFLATION, UNEMPLOYMENT, FEDERAL_FUNDS_RATE, TREASURY_YIELD | Macro environment for investment decisions |
| **Extended Data** | 20+ years historical OHLCV, intraday data, adjusted prices with splits/dividends | Long-term backtesting, dividend tracking |
| **Forex & Commodities** | FX rates (intraday to monthly), WTI, BRENT, GOLD, and more | Currency exposure, commodity correlation |
| **Options Data** | REALTIME_OPTIONS, HISTORICAL_OPTIONS with Greeks | Options strategy analysis |

#### Premium Analytics — TradingView MCP (Higher Tier Option)

| Category | Capabilities | Value for Users |
|----------|-------------|-----------------|
| **Market Screening** | top_gainers, top_losers (NASDAQ, NYSE, crypto exchanges) | Real-time market movers identification |
| **Bollinger Intelligence** | bollinger_scan, rating_filter (proprietary -3 to +3 rating) | Squeeze detection, breakout prediction |
| **Technical Indicators** | RSI, MACD, ADX, Stochastic, SMA20, EMA50, EMA200 | Trend and momentum analysis |
| **Pattern Recognition** | consecutive_candles_scan, advanced_candle_pattern | Candlestick pattern detection (3+ consecutive) |
| **Volume Analysis** | volume_breakout_scanner, smart_volume_scanner, volume_confirmation | Volume-confirmed signals |
| **Multi-Timeframe** | 5m, 15m, 1h, 4h, 1D, 1W, 1M | Short-term to long-term analysis |
| **Exchange Coverage** | NASDAQ, NYSE, BIST + crypto (BINANCE, KUCOIN, BYBIT, etc.) | US stocks and global crypto |

**Premium Tier Benefits:**

- Full technical analysis capability (currently marked "Future" in Standard)
- Sentiment-enriched news analysis (Alpha Vantage)
- Proactive earnings calendar alerts (Alpha Vantage)
- Economic indicators for macro-aware recommendations (Alpha Vantage)
- Insider transaction monitoring (Alpha Vantage)
- Real-time market screeners — top gainers/losers (TradingView)
- Bollinger Band squeeze detection with proprietary rating (TradingView)
- Volume breakout and pattern recognition (TradingView)

#### Interface
- **V1**: Conversational chat agent
- **Future**: Telegram bot, native apps

#### Data Storage
- **Decision**: Database (specific technology TBD)
- **Stores**: User profile, risk preferences, portfolio holdings, conversation history

#### Language
- **Interface**: English

#### Supported Markets
- Markets supported by data vendor (Financial Datasets)
- Primary focus: US stocks
- **V1 Currency:** USD only (technical capability for other currencies built-in, no UX)
- **Crypto:** Not supported in V1

---

## Jobs-to-be-Done

*To be defined in Phase 2 after Vision confirmation*

---

## Non-Functional Requirements

*To be defined after JTBD*

---

## Capabilities & Features

*To be defined in Phase 3*

---

## Increment Roadmap

*To be defined in Phase 4*

---

## Current Increment

*Not started*

---

## Q&A Log (Vision Phase)

### Session 2025-11-30

**Q1: What problem does TradeVision solve?**
A: Beginning investors face information overload (news, reports, charts, expert opinions) and struggle to synthesize this into actionable investment decisions.

**Q2: What value will users get?**
A: An assistant that analyzes their securities portfolio, monitors market conditions, helps form and adjust portfolios, and tracks performance — all without executing trades.

**Q3: Who will use the system?**
A: Retail investors (beginners to advanced), consultants, and experts (to reduce cognitive load).

**Q4: How will users interact?**
A: Conversational dialogue with an agent. Possibly Telegram bot. External MCP server (Financial Datasets) for data.

**Q5: What analysis types?**
A: Fundamental analysis, news analysis, market trend analysis. Technical analysis possible later with Alpha Vantage.

**Q6: How does user communicate portfolio?**
A: V1 — manually via chat. Future — CSV import. Later — broker API integration if product succeeds.

**Q7: What risk profile parameters?**
A: Investment horizon (short/long-term), risk tolerance (3 levels), sector/region preferences, special focus (e.g., undervalued stocks).

**Q8: What kind of recommendations?**
A: Replace stock X with Y, exit position X, suggest sector Z, rebalancing suggestions.

**Q9: Alerts?**
A: Daily background analysis. Alerts on unusual events: volatility, significant price drops, target price reached, events outside risk profile.

**Q10: Data persistence?**
A: Database (technology TBD).

**Q11: Interface language?**
A: English.

**Q12: Which markets?**
A: Whatever the data vendor supports. Focus on US stocks.

**Q13: Non-goals?**
A: No guaranteed predictions, no margin trading support initially, no trade execution.

**Q14: Additional user scenarios?**
A: Added US-6 (Record Purchase), US-7 (Record Sale), US-8 (Import Portfolio), US-9 (Update Cash Balance).

**Q15: What data does a portfolio holding contain?**
A: Ticker, purchase date, purchase price, quantity, currency (technical field, USD default), target price, alert price levels, optional comments.

**Q16: Is cash part of portfolio?**
A: Yes, available cash at broker is an element of the portfolio for management purposes.

**Q17: What defines long-term investment horizon?**
A: Long-term is ≥ 1.5 years (not 1 year as initially assumed).

**Q18: Single-user or multi-user system?**
A: V1 — single user, single portfolio. Future — multiple named portfolios per user. Enterprise — users/roles observing other users' portfolios.

**Q19: Authentication required?**
A: Yes, users will authenticate (mechanism TBD).

**Q20: How are alerts delivered?**
A: Email only in V1. Future: Telegram chat, push notifications (native apps).

**Q21: Currency handling?**
A: V1 — USD only. Technical capability for currency field built-in, but no UX for multi-currency.

**Q22: How to handle partial position sales (cost basis)?**
A: User specifies which position/lot was sold.

**Q23: Who sets target prices and alert levels?**
A: Agent offers suggestions, user confirms. Details to be defined in feature/increment specs.

**Q24: Is CSV import in V1?**
A: No, CSV import is future. V1 supports manual entry and paste in chat.

**Q25: Is crypto in V1 scope?**
A: No, crypto is not supported in V1.

**Q26: Should system display disclaimers?**
A: Yes, system will display disclaimers that recommendations are not professional financial advice.

**Q27: Which holding fields are required vs optional for input?**
A: Required: ticker, purchase date, purchase price, quantity. Optional: target price, alert levels, comments. Target price and alert levels are subject to agent suggestion.

**Q28: Is Telegram interface V1 or Future?**
A: Future. V1 is conversational chat agent only. Alerts in V1 via email only.

**Q29: Is Financial Consultant persona in V1?**
A: Future. This persona requires multi-portfolio support which is not in V1.

**Q30: What are the Financial Datasets MCP server capabilities and limitations?**
A: Reviewed 2025-11-30. Supports: balance sheets, income statements, cash flow, financial metrics, SEC filings (10-K, 10-Q, 8-K), company news, stock prices, company facts, segmented revenues. Limitations: no sector-wide news (per-ticker only), no market-wide events, no technical indicators, no real-time streaming. All V1 requirements are covered with documented workarounds.

**Q31: What are the Alpha Vantage MCP server capabilities?**
A: Reviewed 2025-11-30. Rich feature set including: 50+ technical indicators (SMA, EMA, MACD, RSI, BBANDS, etc.), news with sentiment analysis, earnings call transcripts, top gainers/losers, insider transactions, earnings/IPO calendars, economic indicators (GDP, CPI, inflation, unemployment, interest rates), 20+ years historical data, forex, commodities, options data with Greeks. This will be offered as a Premium tier option for users who need advanced analytics.

**Q32: How will data source tiers work?**
A: Standard tier uses Financial Datasets. Premium tier adds Alpha Vantage and TradingView MCP capabilities: technical analysis, sentiment-enriched news, earnings calendar, economic indicators, insider transactions, real-time market screeners, Bollinger squeeze detection. Premium tier is a higher-cost option for users requiring advanced analytics.

**Q33: What are the TradingView MCP server capabilities?**
A: Reviewed 2025-11-30. Source: https://github.com/atilaahmettaner/tradingview-mcp. Supports US stocks (NASDAQ, NYSE), Turkish stocks (BIST), and crypto exchanges (BINANCE, KUCOIN, BYBIT, etc.). Features: real-time market screeners (top gainers/losers), Bollinger Band intelligence with proprietary rating (-3 to +3), technical indicators (RSI, MACD, ADX, Stochastic, MAs), candlestick pattern recognition, volume analysis (breakout scanner, confirmation). Timeframes: 5m to 1M. Free to use (no API key). Added to Premium tier.

### Open Questions (to resolve later)

- **OQ1:** What benchmark(s) to use for portfolio performance comparison? Options: S&P 500 (SPY), NASDAQ (QQQ), user-defined. Data available via `getStockPrices` for index ETFs.
- **OQ2:** How long is conversation history retained? Policy TBD.
