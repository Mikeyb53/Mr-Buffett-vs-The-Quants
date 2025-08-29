## Executive Summary

#### Background

Legendary investor Warren Buffett advises ***indexing*** strategies for everyday investors seeking to grow long-term wealth.  Sophisticated Wall Street fund managers, on the other hand, have long employed a range of quantitative finance strategies to create wealth while managing risk, including **statistical arbitrage**.  In many ways, these approaches are polar opposites:  indexing stresses buying a diversified portfolio of equities and avoiding picking individual winners and losers.  Statistical arbitrage includes focusing on pairs and small baskets of individual stocks.  Indexing relies on holding stocks for the long-term and resisting trying to time the market.  Statistical arbitrage relies on repetitive, precisely timed trades.

Statistical arbitrage clearly works on Wall Street, but is such a strategy even feasible for individual investors seeking to better the returns of the broader market, but who lack the resources and infrastructure of sophisticated Wall Street firms?  And if yes - how would the performance of such a "do it yourself" statistical arbitrage strategy compare to a broad market index such as the S&P 500?

#### Purpose & Scope

This study seeks to answer these two questions by developing three statistical arbitrage trading strategies and directly comparing their performance against the S&P 500 over a 500-trading day window spanning calendar years 2023 and 2024:
1. trading individual, **mean-reverting stocks** based on short-term price deviations from their stationary mean,
2. trading **cointegrated pairs of stocks** using regression modeling to identify temporary mis-pricing of a stock in the pair, and
3. trading a **basket of stocks** - again relying on statistical modeling to identify and capture abritrage opportunities.

The study focuses on the energy sector and includes **four major oil company stocks, four oil services company stocks**, the ***XLE*** (an exchange traded fund - or ETF, focused exclusively on the broader energy sector) and the ***SPY*** - the ETF representing the S&P 500.  Ultimately, the subject study identifies and evaluates **seven pairs** (see Section 5.2) and **10 baskets** (see Section 6.2) formed by combinations of these ten equities / funds.

#### Strategy Performance

It's no surprise sophisticated firms use statistical arbitrage to generate outperforming returns.  As detailed in Section 7 below, **13 of the 17 pairs/basket strategies outperform the S&P 500** over the evaluation window.  An impressive result - particularly so given that the S&P returned an atypically robust 18% over that same time span.  But with greater returns, often comes greater risk:  not surprisingly, the seventeen trading strategies each experienced greater volatility (i.e., risk) than the benchmark S&P 500.  Four key takeaways:

1. The study's benchmark S&P 500 **returned an annualized 18%** with annualized volatility of 14% for a Sharpe ratio of 0.98.
2. The **least volatile** portfolio option returned 40.8% with volatility of 13.9% (both annualized) for a **Sharpe ratio of 2.64**.
3. The **highest returning** portfolio option returned 158% with volatility of 24.4% (again annualized) for a **Sharpe ratio of 6.31**.
4. The single-stock, mean-reversion suite of strategies (detailed in Section 4), were not carried forward and included in Section 7's Portfolio Management evaluation as they failed to reliably find stationarity in multiple time windows - including the 500-trading day evaluation window.

#### Feasibility

It's no wonder Mr. Buffett recommends indexing.  While statistical arbitrage strategies - even in the study's "do it yourself" form, and applied from west of the Hudson River, generate impressive returns for a reasonable uptick in risk, **they don't come for free**.  Indexing strategies are - by design - "set it and forget it":  there is no maintenance required.  Executing the statistical arbitrage strategies developed as part of this study, and maintaining the models underpinning them requires a significant investment of time and energy.  Beyond monitoring daily price action, arbitrage models have "expiry dates".  Cointegration among stock pairs and baskets comes and goes over time.  Long and short entry and exit points are optimal one week and not so much the next.  Some maintenance tasks can be automated - for an additional investment of time.

#### The Verdict

Expect to get out what you put in.  If the investment of time and energy is possible, significant returns can be had!

#### Future Work:
Time constraints drove a number of project scoping decisions leaving a number of potential improvements to explore.
- A significant number of 4, 5, and 6-stock baskets were identified and not evaluated.  Given the strong performance of multiple basket strategies that were evaluated, it is expected including some of these additional baskets could improve the risk profile of a portfolio of SA strategies.
- The performance of the strategies versus the S&P 500 benchmark was evaluated on only a single 500-trading day window.  Expanding that evaluation to include "black swan" events such as the COVID-19 pandemic and the Russian invasion of Ukraine could provide useful insight into the potential risks of SA strategies versus indexing.
- Model tuning and validation was completed for the pairs strategies, but not for the basket strategies.  While the support vector and random forest regression algorithms performed equally well (and outperformed simple linear regression) in the pairs strategies, model tuning had limited impact on performance.  Nonetheless, back-testing the algorithms in the basket strategy is an important step.
