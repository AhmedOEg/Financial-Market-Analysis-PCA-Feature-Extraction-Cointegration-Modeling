# Financial Market Analysis: PCA Feature Extraction & Cointegration Modeling
## This notebook analyzes historical U.S. stock and ETF prices (2020–2025) across two quantitative finance challenges: Data Preparation and ETF Exploration


    • Data Preparation: Loads daily closing prices for 29 Dow Jones stocks (excluding WBA), 
      reviews summary statistics, and calculates daily log returns.
      
    • Correlation Analysis: Builds a correlation matrix and heatmap to visualize how the 29 stocks move together.
      
    • Principal Component Analysis (PCA): Standardizes the returns and applies PCA to reduce dimensionality 
      and extract the main factors driving market variance.
      
    • PCA Weights & Variance: Inspects the first principal component's stock loadings 
      and plots individual and cumulative explained variance across the top 20 components.
      
    • ETF Exploration: Loads daily closing prices for two S&P 500 ETFs (SPY and IVV) 
      and plots both series alongside their price difference.
      
    • Stationarity Testing: Runs Augmented Dickey-Fuller (ADF) tests on price levels 
      and first differences to verify that raw prices are non-stationary while daily changes are stationary.
      
    • Cointegration Testing: Uses Engle-Granger and Phillips-Ouliaris tests 
      to confirm a stable long-run equilibrium relationship between SPY and IVV.
      
    • Error Correction Model (UECM): Fits an Unrestricted Error Correction Model 
      to capture short-run adjustments and long-run equilibrium, then checks residual autocorrelation with the Durbin-Watson test.
      
    • Cointegrating Spread: Uses the model's long-run coefficients 
      to calculate and plot the resulting cointegrating spread fluctuating around zero.
