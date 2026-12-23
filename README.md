The project focuses on forecasting the volatility of forex currency pairs using the EGARCH model at a 5-minute timeframe.

It includes a custom Forex function that can be called by specifying the forex symbol in the quotation format used by Yahoo Finance and setting the timeframe to `5m`, as the model is specifically designed for this interval. The function then automatically retrieves the historical data from Yahoo Finance, processes it through the EGARCH model, and presents the relevant results through graphical visualizations.
