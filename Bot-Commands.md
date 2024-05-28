The FrogOracle Discord bot exposes multiple "/" commands which uses can execute at any time.

<p align="center"><img src="https://github.com/Nath5/FrogOracleDocumentation/assets/6063053/ef2f643f-93b1-42a1-90fe-3e55f700a20c" width="600"></p>
<br><br>
  
# Specific Ticker Commands

The following commands are specific to a given stock.
<br><br>

## Support / Resistance Levels
```sh
/levels {TICKER} {DAYS}
```

This command will compute support and resistance levels for the provided stock and create a webpage with the chart and some basic company overview information. 

<p align="center"><img src="https://github.com/Nath5/FrogOracleDocumentation/assets/6063053/ff99c280-7ccd-4b5b-826a-dbe32d34b71d" width="600"></p>

## Full Stock Overview Page
```sh
/sr {TICKER} {DAYS}
```

This command will compute support and resistance levels as well as a deep dive into lots of information for the provided stock and create a webpage with the chart and all the aggregating information. See [Stock Info Pages](https://github.com/Nath5/FrogOracleDocumentation/wiki/Stock-Info-Page" width="600">

## Sympathy Page
```sh
/sym {TICKER}
```

Searches for other companies that often more together with the provided ticker or have similar company descriptions.

<p align="center"><img src="https://github.com/Nath5/FrogOracleDocumentation/assets/6063053/4ce185a1-c6c4-4a03-896a-698cc3c9dc73" width="600"></p>

<p align="center"><img src="https://github.com/Nath5/FrogOracleDocumentation/assets/6063053/8c94992c-f714-4278-98f8-c59b3c2d68cd" width="600"></p>

## Compliance Details
```sh
/compliance {TICKER}
```

Pulls compliance violations for the provided ticker.

<p align="center"><img src="https://github.com/Nath5/FrogOracleDocumentation/assets/6063053/f2354ac1-aeff-4ad8-bff0-d9bf5f33cd69" width="600"></p>

## SEC Filings
```sh
/fil {TICKER} {DAYS} {ALL}
```

Pulls SEC filings for the provided ticker over the last DAYS days. If the ALL parameter is set to true it pulls all filings types if false it will only pull those related to offerings.

<p align="center"><img src="https://github.com/Nath5/FrogOracleDocumentation/assets/6063053/e00e62d0-ae74-4ae7-8bf0-cfddf7c98d03" width="600"></p>

## Compliance
```sh
/compliance {TICKER}
```

Checks if there are any compliance issues for the provided ticker.

<p align="center"><img src="https://github.com/Nath5/FrogOracleDocumentation/assets/6063053/95b82f98-17fe-4e9c-ace3-330f91ccf4c9" width="600"></p>

## Insider Transactions
```sh
/insider {TICKER} {HOWMANY}
```

Retrieves up to "HOWMANY" recent insider Buys / Sells for the provided ticker.

<p align="center"><img src="https://github.com/Nath5/FrogOracleDocumentation/assets/6063053/c198354c-56b9-4487-b8dc-476ef56c8966" width="600"></p>

## Borrow Rate Info
```sh
/borrow {TICKER}
```

Pulls the latest borrow rate information about the provided ticker.

<p align="center"><img src="https://github.com/Nath5/FrogOracleDocumentation/assets/6063053/9a5e2fcc-09ec-40c5-b36f-87558c261d6a" width="600"></p>

## Available Cash
```sh
/cash {TICKER}
```

Pulls the current run rate ( available cash ) for the provided ticker.

## Current Float
```sh
/float {TICKER}
```

Pulls the current float for the provided ticker.

<p align="center"><img src="https://github.com/Nath5/FrogOracleDocumentation/assets/6063053/4b08b273-c5d9-4931-9de5-05f35f7d51df" width="600"></p>

## Trending Ticker
```sh
/trend {TICKER}
```

Checks if the ticker is in the top 100 ST trending tickers.

<p align="center"><img src="https://github.com/Nath5/FrogOracleDocumentation/assets/6063053/edeb5f8e-1966-447a-8e98-88f2e7e33c30" width="600"></p>

## Finviz Info
```sh
/fin {TICKER}
```

Pulls basic information from finviz about the provided ticker.

<p align="center"><img src="https://github.com/Nath5/FrogOracleDocumentation/assets/6063053/c43c5896-1a4f-45dc-bde6-093cf257d91d" width="600"></p>


# General Market / Search Commands

The following commands are used to retrieve general market data or search for stocks based on certain criteria.
<br><br>

## Keyword Search
```sh
/search {KEYWORDS}
```

The search command searches through the FrogOracles database of tickers and extracts those that match the provided query and float.  You can use "|" to look for keyword A or B and "&" to require A & B as seen the example below. You can not use spaces for multiple words. There must be a "&"  in between. If you wanted to search "crypto currency" you would use "crypto & currency".

<p align="center"><img src="https://github.com/Nath5/FrogOracleDocumentation/assets/6063053/dfbf89ac-2894-4615-806e-58be05f400be" width="600"></p>

<p align="center"><img src="https://github.com/Nath5/FrogOracleDocumentation/assets/6063053/d1a9e0ab-911c-402b-9b8b-0cf2d7a74ae1" width="600"></p>

## Pattern Screener 
```sh
/screen
```

Pulls data from online sources providing a list of tickers that fit different candle stick patterns. The data updates throughout the day.

<p align="center"><img src="https://github.com/Nath5/FrogOracleDocumentation/assets/6063053/63008cf4-1ce2-43c4-8bc0-0855cff450cb" width="600"></p>

Clicking one of the buttons will search for that pattern.

<p align="center"><img src="https://github.com/Nath5/FrogOracleDocumentation/assets/6063053/67705588-35cf-4011-9858-a06931d3a38b" width="600"></p>

<p align="center"><img src="https://github.com/Nath5/FrogOracleDocumentation/assets/6063053/95ebd1a2-a9cb-4f34-a7ce-13b3fdaa03b9" width="600"></p>

## Futures Status
```sh
/fin_futures
```

Pulls futures data from finviz.

<p align="center"><img src="https://github.com/Nath5/FrogOracleDocumentation/assets/6063053/d0d8a5a9-01cc-4281-acb1-34ffe0db1b42" width="600"></p>

## Finviz Movers
```sh
/fin_movers
```

Pulls the top gainers and losers from finviz.

<p align="center"><img src="https://github.com/Nath5/FrogOracleDocumentation/assets/6063053/d6fdb676-1d36-4b95-b3c0-39634f25dee4" width="600"></p>


