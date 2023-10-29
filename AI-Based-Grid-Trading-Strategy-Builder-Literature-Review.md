# AI Based Grid Trading Strategy Builder Literature Review

## Table Of Contents

## Abstract

## Introduction

## Stock Markets

## Derivatives Market

## Trading Indicators

Trading in financial markets is a complex and dynamic endeavor, requiring a plethora of tools and strategies to navigate its intricacies successfully. One such set of tools that has gained prominence over the years is trading indicators. These technical tools offer traders, investors, and analysts an array of data-driven insights that help inform trading decisions.

### Historical Development of Trading Indicators

The use of trading indicators can be traced back to the early days of financial markets. In the 18th century, Japanese rice trader Munehisa Homma developed candlestick charts, which laid the foundation for modern technical analysis. Since then, various trading indicators have been created, refined, and adapted to different asset classes and trading styles. Notable milestones in the development of trading indicators include the creation of moving averages, relative strength index (RSI), and the stochastic oscillator. [1]

### Types of Trading Indicators

Trading indicators can be broadly categorized into several types, each with its unique characteristics and applications. Some common types include:

1.	Trend-following Indicators: These indicators help traders identify the prevailing market trend, allowing them to buy in an uptrend and sell in a downtrend. Examples include moving averages and the Moving Average Convergence Divergence (MACD). [2]

2.	Momentum Indicators: These indicators measure the speed and strength of price movements, assisting traders in identifying potential trend reversals. Examples include the Relative Strength Index (RSI) and the Stochastic Oscillator. [3]

3.	Volatility Indicators: Volatility indicators provide insights into market volatility, helping traders assess the risk associated with a particular asset. The Bollinger Bands and Average True Range (ATR) are examples of such indicators. [4]

4.	Volume Indicators: Volume indicators focus on trading volume, helping traders understand the strength of price movements. On-Balance Volume (OBV) and the Money Flow Index (MFI) are well-known volume indicators. [5]

5.	Oscillators: Oscillators, like the Commodity Channel Index (CCI) and the Relative Strength Index (RSI), are used to identify overbought and oversold conditions in the market. [6]

### Applications of Trading Indicators

Trading indicators are essential tools for traders and investors. They offer numerous applications, including:

1.	Signal Generation: Trading indicators generate buy and sell signals, helping traders make timely and informed decisions.

2.	Risk Management: By providing insights into market conditions, indicators assist in setting stop-loss orders, determining position sizes, and managing risk effectively.

3.	Confirmation of Analysis: Trading indicators can validate or invalidate conclusions drawn from other forms of analysis, such as fundamental analysis or chart patterns.

4.	Strategy Development: Traders use indicators to create and refine trading strategies that align with their goals and risk tolerance.

### Effectiveness and Limitations of Trading Indicators

While trading indicators are invaluable tools, they are not without limitations. Their effectiveness varies depending on market conditions and the asset being traded. Common challenges include:

1.	Lagging Nature: Many indicators are lagging in nature, meaning they provide information about past price movements. Traders must be aware of this delay when making decisions.

2.	False Signals: Indicators can produce false signals during ranging or sideways markets, leading to potential losses if not used judiciously.

3.	Over-Reliance: Traders may become overly reliant on indicators, neglecting other essential aspects of trading, such as risk management and psychological discipline.

4.	Interpretation Complexity: Understanding and interpreting trading indicators require a degree of expertise, which can be a barrier for novice traders.

### Commonly Used Trading Indicators

#### Relative Strength Index (RSI):

The Relative Strength Index, commonly known as RSI, is a momentum oscillator that measures the speed and change of price movements. RSI oscillates between 0 and 100 and is typically used to identify overbought and oversold conditions in the market. A reading above 70 suggests overbought conditions, indicating a potential reversal, while a reading below 30 suggests oversold conditions, indicating a potential upward reversal. [7]

The Relative Strength Index (RSI) is calculated using the following formula:

RSI = 100 - [100 / (1 + RS)]

Where RS (Relative Strength) is the average of 'n' days' up closes divided by the average of 'n' days' down closes. 'n' is typically set to 14. 

#### Moving Average Convergence Divergence (MACD):

The MACD is a trend-following momentum indicator that displays the relationship between two moving averages of a security's price. It consists of a MACD line (the difference between the 12-period and 26-period exponential moving averages) and a signal line (a 9-period exponential moving average of the MACD line). Traders use MACD crossovers as buy or sell signals, with bullish crossovers (MACD line crossing above the signal line) signaling potential long positions and bearish crossovers (MACD line crossing below the signal line) suggesting potential short positions. [8]

The MACD is calculated as follows:

MACD Line = 12-period EMA - 26-period EMA
Signal Line = 9-period EMA of MACD Line
MACD Histogram = MACD Line - Signal Line

#### Simple Moving Average (SMA) and Exponential Moving Average (EMA):

Moving averages, both simple and exponential, are trend-following indicators that smooth out price data over a specified time period. The SMA gives equal weight to each data point in the calculation, whereas the EMA assigns more weight to recent prices. Traders use moving averages to identify trends, support and resistance levels, and crossovers for potential trading signals. [9]

The Simple Moving Average (SMA) is calculated by adding up the closing prices over a specific period ('n') and then dividing by 'n'. The Exponential Moving Average (EMA) gives more weight to recent prices, and it is calculated using a formula like this:

EMA = (Closing Price - EMA[previous day]) * (2 / (n + 1)) + EMA[previous day]

'n' is the number of periods, typically 20 or 50, depending on the trader's preference.

#### Bollinger Bands:

Bollinger Bands consist of a simple moving average (typically 20 periods) and two standard deviation bands (typically set at 2 standard deviations above and below the moving average). Bollinger Bands help traders assess price volatility and identify potential overbought or oversold conditions. When the price touches or crosses the upper band, it may indicate overbought conditions, while touching or crossing the lower band may suggest oversold conditions. [10]

Bollinger Bands consist of three lines: the middle band (SMA), the upper band, and the lower band. The upper band is calculated as the sum of the middle band and twice the standard deviation of the price over a specified period ('n'). The lower band is calculated as the middle band minus twice the standard deviation. The standard deviation is calculated from the closing prices over 'n' periods.

#### Average True Range (ATR):

The Average True Range is a volatility indicator that measures the average range between the daily high and low prices over a specific time period. ATR provides traders with insights into the level of price volatility and helps them determine appropriate stop-loss and take-profit levels. A higher ATR suggests higher volatility and, consequently, larger position size or wider stops may be warranted. [11]

ATR is calculated as the average of the true ranges over a specified period ('n'). The true range is the largest of the following three values:
•	Current high minus current low.
•	Absolute value of the current high minus the previous close.
•	Absolute value of the current low minus the previous close.
A higher ATR value indicates greater price volatility.

#### Stochastic Oscillator:

The Stochastic Oscillator is a momentum oscillator that compares the closing price of an asset to its price range over a specified period. It generates values between 0 and 100. Traders use the Stochastic Oscillator to identify overbought and oversold conditions. Readings above 80 suggest overbought conditions, while readings below 20 suggest oversold conditions. [12]

The Stochastic Oscillator is calculated using the following formula:

%K = [(Closing Price - Lowest Low in 'n' periods) / 
(Highest High in 'n' periods - Lowest Low in 'n' periods)] * 100

%D is a smoothed version of %K and is calculated as a simple moving average of %K over 'm' periods. Common values for 'n' and 'm' are 14 and 3, respectively. The Stochastic Oscillator provides values between 0 and 100, with readings above 80 indicating overbought conditions and readings below 20 indicating oversold conditions.


## Algorithmic Trading 

## Grid Trading

## Tools

## Conclusion

## References
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

[1] | Samuelsson, "The History of Technical Analysis," 11 September 2023. [Online]. Available: https://therobusttrader.com/the-history-of-technical-analysis/. [Accessed October 2023].
-- | --
[2] | C. Mitchell, "Trend Trading: The 4 Most Common Indicators," 15 March 2022. [Online]. Available: https://www.investopedia.com/articles/active-trading/041814/four-most-commonlyused-indicators-trend-trading.asp. [Accessed October 2023].
[3] | Elearnmarkets, "Top 5 Momentum Indicators that Analyses Trend Strength," 7 September 2023. [Online]. Available: https://blog.elearnmarkets.com/top-5-momentum-indicators/. [Accessed October 2023].
[4] | Elearnmarkets, "5 Important Volatility Indicators that Traders should know," 19 September 2023. [Online]. Available: https://blog.elearnmarkets.com/know-5-important-volatility-indicators/. [Accessed October 2023].
[5] | Elearnmarkets, "9 Types of Volume Indicators a trader should know," 7 September 2023. [Online]. Available: https://blog.elearnmarkets.com/volume-indicator/#4-money-flow-index. [Accessed October 2023].
[6] | tradeciety.com, "5 BEST TRADING OSCILLATOR INDICATORS TO FIND MARKET ENTRIES," 15 March 2021. [Online]. Available: https://tradeciety.com/5-best-trading-oscillator-indicators-to-find-market-entries. [Accessed October 2023].
[7] | "Relative strength index," [Online]. Available: https://en.wikipedia.org/wiki/Relative_strength_index. [Accessed October 2023].
[8] | "MACD," [Online]. Available: https://en.wikipedia.org/wiki/MACD. [Accessed October 2023].
[9] | "Moving average," [Online]. Available: https://en.wikipedia.org/wiki/Moving_average. [Accessed October 2023].
[10] | "Bollinger Bands," [Online]. Available: https://en.wikipedia.org/wiki/Bollinger_Bands. [Accessed October 2023].
[11] | "Average true range," [Online]. Available: https://en.wikipedia.org/wiki/Average_true_range. [Accessed October 2023].
[12] | "Stochastic oscillator," [Online]. Available: https://en.wikipedia.org/wiki/Stochastic_oscillator. [Accessed October 2023].

</html>