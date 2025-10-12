# Vol
Volatility files

## Python File Descriptions

### Black76.py
Implements the Black-76 options pricing model for futures contracts.
Calculates theoretical option prices, Greeks (delta, gamma, theta, vega, rho), and implied volatility.
Processes SPX option data from database and outputs calculated VIX values for different expirations.

### GetDeltaThroughTime.py
Retrieves option strike data for specific delta targets over time periods.
Finds the closest strike to a target delta for given expiration dates and option types.
Returns time series data of strikes, deltas, bid/ask prices, and implied volatilities.

### Historical_CBOE_Download.py
Downloads historical CBOE option data from FTP server and loads it into database.
Processes ZIP files containing daily option market data for SPX options.
Handles data extraction, parsing, and database insertion for historical backtesting.

### Historical_CBOE_Download_Daily.py
Downloads and processes individual daily CBOE option data files.
Connects to FTP server to retrieve specific dated option data files.
Extracts and inserts single-day option market data into the database.

### ImportFromExcel.py
Imports VIX calculation data from Excel spreadsheets for validation purposes.
Reads predefined option data from CBOE white paper examples.
Returns formatted data lists for near and far expiry option series.

### InterpolateUSYield.py
Interpolates US Treasury yield rates for option pricing calculations.
Retrieves yield curve data from database and handles missing data points.
Provides risk-free rate calculations needed for options pricing models.

### LoadAllCBOEData.py
Orchestrates the automated loading of all CBOE market data sources.
Runs scheduled tasks to download VIX, VIX futures, and option data.
Includes logging functionality and error handling for data pipeline automation.

### LoadCBOEoptions.py
Processes and loads CBOE option data from CSV files into database.
Parses option market data including strikes, prices, Greeks, and implied volatility.
Handles both SPX and SPXW option series with appropriate expiration formatting.

### LoadUSTreasuryData.py
Loads US Treasury yield data from Excel files into database.
Processes historical yield curve data across multiple maturities (1M to 30Y).
Validates and inserts Treasury rates needed for risk-free rate calculations.

### LoadVIX.py
Downloads and loads daily VIX index data from CBOE website.
Retrieves opening, high, low, and closing VIX values for each trading day.
Maintains historical VIX database for volatility analysis and backtesting.

### LoadVIXFutureInterestRate.py
Calculates implied interest rates from VIX futures contract prices.
Processes VIX futures expiry data to derive risk-free rates.
Updates database with calculated implied rates for futures-based pricing.

### LoadVIXFutures.py
Downloads and loads VIX futures contract data from CBOE.
Retrieves settlement prices and market data for VIX futures across expirations.
Maintains database of futures prices for volatility strategy analysis.

### LogContract_Neuberger.py
Implements log-contract variance swap pricing using Neuberger methodology.
Calculates theoretical option prices using Black-Scholes and foreign exchange models.
Provides mathematical framework for variance and volatility derivative pricing.

### Replicate_VIX_Calculation.py
Replicates the official CBOE VIX calculation methodology.
Processes SPX option chains to calculate variance contributions by strike.
Validates calculated VIX values against official CBOE published values.

### StrategyCheck.py
Analyzes volatility trading strategies using historical data.
Backtests delta-hedged option strategies against VIX futures.
Generates performance reports and visualizations for strategy evaluation.

### Test.py
Contains database connection tests and sample SQL queries.
Validates database connectivity and data retrieval functionality.
Used for development testing and debugging database operations.

### US_Treasury_Yields_Scrape.py
Web scrapes current US Treasury yield data from Treasury.gov website.
Extracts daily yield curve data across multiple maturities.
Loads current yield rates into database for real-time option pricing.

### VIXCalculated.py
Calculates VIX values using stored option data and saves to database.
Processes multiple expiration cycles to generate continuous VIX time series.
Validates calculated values against market-published VIX data.

### VIXCalculatedTimeScaled.py
Performs time-scaled VIX calculations for specific date and expiration.
Implements single-point VIX calculation with custom parameters.
Used for testing and validation of VIX calculation methodology.

### VIXCalculated_LoadAllHistorical.py
Calculates historical VIX values for entire database of option data.
Processes all available option expirations to create complete VIX history.
Generates comprehensive historical VIX dataset for backtesting and analysis.

### VIXFutureOptionExpiryList.py
Provides mapping between VIX futures contracts and corresponding SPX option expirations.
Contains historical data linking futures settlement dates to option expiry dates.
Used for volatility strategy analysis and futures-options arbitrage calculations.

### VIX_By_Date.py
Calculates VIX values for specific historical dates using stored data.
Compares calculated VIX against actual market values for validation.
Provides date-specific VIX calculation functionality for research purposes.

### calculateVIXFromSingleExpiry.py
Core VIX calculation engine for individual option expiration series.
Implements CBOE methodology for variance calculation from option prices.
Returns calculated VIX value and detailed strike-level contribution data.

### calculateVIXFromSingleExpiry_Analytics.py
Enhanced VIX calculation with comprehensive analytics and reporting.
Generates detailed Excel reports with charts and performance metrics.
Includes delta hedging analysis and PnL calculations for volatility strategies.

### getDailyPnL.py
Calculates daily profit and loss for volatility trading strategies.
Processes option positions, VIX futures, and delta hedging transactions.
Provides detailed PnL breakdown and risk metrics for strategy evaluation.

### theDataEngine.py
Central data processing engine for volatility strategy backtesting.
Aggregates option data, VIX calculations, and futures prices by expiration.
Provides unified data interface for strategy analysis and performance measurement.

### tradingStrategy.py
Template framework for implementing volatility trading strategies.
Processes historical data to simulate strategy performance over time.
Provides foundation for developing and testing custom volatility strategies.
