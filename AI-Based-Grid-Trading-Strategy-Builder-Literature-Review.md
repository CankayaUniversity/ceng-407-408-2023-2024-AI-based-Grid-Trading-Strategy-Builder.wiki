# AI Based Grid Trading Strategy Builder Literature Review

## Table Of Contents

* [Abstract](3-2024-AI-based-Grid-Trading-Strategy-Builder/wiki/AI-Based-Grid-Trading-Strategy-Builder-Literature-Review#abstract)
* [Özet](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/wiki/AI-Based-Grid-Trading-Strategy-Builder-Literature-Review#özet)
* [Introduction](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/wiki/AI-Based-Grid-Trading-Strategy-Builder-Literature-Review#introduction)
* [Spot Markets](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/wiki/AI-Based-Grid-Trading-Strategy-Builder-Literature-Review#spot-markets)
* [Derivatives Market](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/wiki/AI-Based-Grid-Trading-Strategy-Builder-Literature-Review#derivatives-market)
* [Orders](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/wiki/AI-Based-Grid-Trading-Strategy-Builder-Literature-Review#orders)
* [Crypto Exchanges](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/wiki/AI-Based-Grid-Trading-Strategy-Builder-Literature-Review#crypto-exchanges)
* [Trading Indicators](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/wiki/AI-Based-Grid-Trading-Strategy-Builder-Literature-Review#trading-indicators)
* [Algorithmic Trading](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/wiki/AI-Based-Grid-Trading-Strategy-Builder-Literature-Review#algorithmic-trading)
* [Grid Trading](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/wiki/AI-Based-Grid-Trading-Strategy-Builder-Literature-Review#grid-trading)
* [Tools](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/wiki/AI-Based-Grid-Trading-Strategy-Builder-Literature-Review#tools)

## Abstract

This paper presents a comprehensive exploration of AI-based grid trading strategies within the context of financial markets, with a particular focus on cryptocurrency and futures markets. The study delves into the historical evolution of spot markets, the intricacies of order types, the emergence of crypto exchanges, and the transformative impact of decentralized finance (DeFi). Furthermore, it examines the dynamics of derivatives markets, emphasizing the interaction between cryptocurrencies and futures contracts. The paper elucidates the significance of perpetual futures in risk management and their pivotal role in cryptocurrency markets. Additionally, it investigates the historical development, types, applications, and limitations of trading indicators, shedding light on their effectiveness in algorithmic trading. The exploration culminates in an analysis of grid trading, delineating its key concepts, advantages, and disadvantages.

## Özet

Bu makale, finansal piyasalardaki yapay zeka tabanlı grid ticaret stratejilerini kapsamlı bir şekilde inceleyerek, özellikle kripto para ve vadeli işlemler piyasalarına odaklanmaktadır. Çalışma, spot piyasaların tarihsel evrimine, sipariş türlerinin karmaşıklıklarına, kripto borsalarının ortaya çıkışına ve merkezi olmayan finansın (DeFi) dönüştürücü etkisine derinlemesine inmektedir. Ayrıca, türev piyasaların dinamiklerini inceleyerek özellikle kripto paralar ile vadeli işlemler arasındaki etkileşimi vurgular. Makale, süresiz vadeli işlemlerin risk yönetimindeki önemini ve kripto para piyasalarındaki kilit rolünü açıklar. Ayrıca, ticaret göstergelerinin tarihsel gelişimini, türlerini, uygulamalarını ve sınırlamalarını inceleyerek, algoritmik ticarette etkinliklerine ışık tutar. Keşif, grid ticaretinin ana konseptlerini, avantajlarını ve dezavantajlarını belirleyerek sona ermektedir.

## Introduction

In recent years, the financial landscape has witnessed a paradigm shift with the advent of AI-based grid trading strategies. This paper embarks on an in-depth exploration, commencing with an examination of spot markets and their historical evolution. The discussion extends to technical terms, order types, and the evolution of crypto exchanges, distinguishing between decentralized and centralized platforms. A dedicated section unfolds the intricate relationship between cryptocurrencies and futures contracts, unraveling the creation of crypto futures and their impact on price discovery and market integration. Practical applications of grid trading in crypto futures are illustrated, emphasizing its role in setting price levels and enabling automatic execution. The paper also explores option markets, perpetual futures, and the historical development of trading indicators, providing a foundational understanding for subsequent discussions on algorithmic trading and grid trading.

## Spot Markets
Spot markets are markets where the buying or selling of financial assets takes place instantly at the latest price. Also known as the cash market.

#### Historical Evolution of Spot Markets
Spot markets have a history dating back to ancient civilizations where people traded goods for immediate delivery. Commodities such as precious metals such as gold and silver, agricultural products, energy products and industrial metals are traded in spot markets. The foreign exchange market is also an important part of spot markets.

The first spot market for trading shares was established in Amsterdam in the 17th century. The Amsterdam Stock Exchange was the world's first stock exchange to allow trading in stocks and bonds. Later, spot markets began to emerge in other financial centers.

#### Technical Terms in the Spot Market
* **Spot Price:** It is the instant buying and selling price of an asset.
* **Bid Price:** It is the price that an investor who wants to buy an asset agrees to pay.
* **Ask Price:** It is the price that an investor who wants to sell an asset agrees to buy. 
* **Spread:** It is the difference between the buying price and the selling price. 
* **Marginal Buying/Selling:** It is a buying-selling transaction carried out at the current price of an asset. 
* **Liquidity:** The degree to which an asset can be easily bought and sold in the spot market. 
* **T+1, T+2, T+3:** Refers to post-transaction clearing periods. T+1 means that the settlement will take place one day after the day the transaction takes place, and T+2 means that the settlement will take place two days after the day the transaction takes place. 
* **Settlement Date:** It refers to the date on which a transaction will be financially settled.[e1]

## Derivatives Market
#### Definition and Functioning of Future Markets

Futures markets, also known as futures exchanges, are financial markets where standardized contracts for the future delivery of assets, such as commodities, financial instruments, or securities, are bought and sold. These contracts are binding agreements that obligate the parties involved to exchange the underlying asset at a predetermined price and date. Futures markets serve as a platform for hedgers and speculators to manage risk and make bets on future price movements. [a1]
Futures markets typically consist of a central marketplace where contracts are traded. These markets have a standardized contract size, expiration date, and delivery method. Traders can enter into long (buy) or short (sell) positions in these contracts. The central marketplace provides transparency and liquidity by matching buyers and sellers. Various regulatory bodies oversee the operations to ensure fair and orderly trading. [a2]

#### Types of Futures Markets

There are various types of futures markets, categorized based on the underlying assets they involve. Common types include agricultural futures, energy futures, financial futures, and interest rate futures. Each type has its own unique set of contracts and characteristics, tailored to the specific asset class.

#### Interaction between Cryptocurrencies and Futures Contracts
The interaction between cryptocurrencies and futures contracts represents the intersection of the digital asset space with traditional financial markets. Cryptocurrency futures allow traders to speculate on the future price of cryptocurrencies without owning the underlying assets, bringing the dynamics of cryptocurrencies into the established world of futures trading. [a3]

#### Creation of Crypto Futures and Why this Interaction is Important
The creation of cryptocurrency futures is significant for various reasons. It provides market participants, including institutional investors, with a regulated and standardized way to gain exposure to the crypto market. [a4]


#### Definition of Option Markets

Option markets are financial markets where participants trade financial instruments known as options. Options are derivatives that give the holder the right, but not the obligation, to buy (call option) or sell (put option) an underlying asset at a predetermined price (strike price) within a specified time frame (expiration date). These markets provide investors with opportunities to hedge risk, speculate on future price movements, and enhance portfolio management strategies. [a5]

#### Functioning of Option Markets

The functioning of option markets involves the buying and selling of options. Market participants, including option buyers and sellers, create a market for these contracts. Option prices, known as premiums, are determined by factors such as the underlying asset's price, the strike price, time to expiration, implied volatility, and interest rates. Call options are typically used for bullish strategies, speculation on price increases, and hedging against short positions, while put options are employed for bearish strategies, speculation on price decreases, and hedging against long positions. 

### Perpetual Futures

#### Fundamentals of Perpetual Futures

Perpetual futures, often referred to as perpetual swaps, are a type of derivative financial instrument commonly used in cryptocurrency markets. These contracts are designed to track the price of an underlying asset, such as Bitcoin or Ethereum, and they allow traders to speculate on the future price movements of these assets without owning them. Perpetual futures contracts have distinct characteristics that set them apart from traditional futures contracts, making them a popular choice among cryptocurrency traders. [a6]

#### How Perpetual Futures Work

##### 1. Opening a Position:
Perpetual futures contracts enable traders to take long (buy) or short (sell) positions on an underlying asset without an expiration date. To open a position, a trader typically deposits an initial margin, which acts as collateral for the trade. The leverage available in these contracts allows traders to control a larger position size than their initial margin, increasing both potential gains and losses. The absence of an expiration date means that traders can hold their positions indefinitely, allowing for greater flexibility in managing their trades.

##### 2. Funding Mechanism:
One distinctive feature of perpetual futures is the funding mechanism. To prevent the contract's price from deviating significantly from the underlying asset's spot price, a funding rate is periodically paid by one side of the contract to the other. This rate is determined by the market's supply and demand dynamics. If the perpetual contract's price is above the spot price, long positions pay short positions, and vice versa. The funding mechanism ensures that the contract remains closely aligned with the spot market.

##### 3. Continuous Trading:
Unlike traditional futures contracts with fixed expiration dates, perpetual futures contracts trade continuously, 24/7. This continuous trading is enabled by the funding mechanism and the absence of a maturity date, allowing traders to enter and exit positions at any time. The liquidity and availability of trading opportunities in perpetual futures markets make them attractive for both day traders and long-term investors.

##### 4. Risk Management:
Risk management is a crucial aspect of trading perpetual futures. Given the high leverage that these contracts offer, traders can face substantial gains or losses in a short period. Effective risk management includes setting stop-loss orders, monitoring funding rates, and managing position sizes to avoid liquidation. Additionally, understanding the risks associated with market volatility and funding rate fluctuations is essential for traders to protect their capital effectively.

## Orders
### Order Types

#### **Market Order**
This order type determines the market price at which a share is currently traded (its current price). Market orders provide immediate buying and selling at the current price, but require liquidity to be executed. Investors generally prefer to place market orders if they want their transactions to be executed very quickly. Share prices are highly variable, positively or negatively, within seconds. Since the market price may be very variable in case of sudden price movements, your order may be executed at a price you do not want. There may be risks such as buying at a higher price or selling at a cheaper price.

#### **Limit Order**
This order type allows you to place an order to buy or sell an asset at the price and amount you want. We cannot place a buy order more expensive than the market price or a sell order cheaper than the market price. When placing a limit buy order, this order is placed at the lowest price the stock is expected to reach. Thus, they aim to buy shares at the cheapest price. When placing a limit sell order, this order is placed at the highest price the stock is expected to reach. This time, it aims to make the highest profit by selling its shares at the highest price. However, in order for an order to be executed, a buyer and a seller are needed. If there are not enough stocks in the market to qualify for a limit order, it may be executed partially or not at all.

#### **Stop Order**
This order type aims to minimize the risk of loss by adhering to trading strategies. We can buy at a higher price or sell at a lower price. The investor's expectation is that the stock price will continue its movement in the same direction after passing the stop level. Investors set a "stop price" condition for the execution of buy-sell orders at the market price. Thus, for orders to be executed, the stock must reach or exceed the stop price level. When the share price reaches the stop price level, a buy or sell order at the market price becomes active. It is used to place a sell order to reduce the loss if the price falls, or to place a buy order to avoid missing the opportunity if the price rises.

#### **Stop Limit Order**
A stop limit order is similar to a stop order with a small difference. When the stop price condition is met, our buy-sell order becomes active not at the market price, but at the limit price we determine. Investors do not aim for the stock to continue uninterrupted when it reaches the stop price level, but for it to continue its previous movement after changing direction. As with a limit order, if the price of the stock does not reach the limit price level or cannot find enough buyers and sellers at that level, your limit order may not be executed.

#### **Following Order**
In this order type, the investor can sell the stock at the highest price or buy it at the lowest price. Your sell order follows the rising stock, and your buy order follows the falling stock. Thus, it aims to sell at the highest and buy at the lowest. If the price of the stock reverses the direction of earnings, the order remains fixed in place. Traders do not need to manually move the stop point. The point to be careful is not to set it too far or too close to the market price. Because if it is too far, there may be unnecessary losses; if it is too close, the transaction may be closed before making a profit. [e2]

### Order Books
An order book is an electronic list of orders to buy and sell assets. It lists the prices buyers and sellers are willing to pay and how many orders were placed for a particular price. In other words, it is used to understand the market demand and price movements of a financial asset. It also increases market transparency. It is constantly updated simultaneously. It also provides a record of past transactions. Some participants may choose to remain anonymous. Order books are also known as “Continuous Book”.[e3]

* **Buy (Bid) Orders:** Buy orders are placed at a price below the current price of the asset.
* **Sell (Ask) Orders:** Sell orders are generally placed at a price above the current price of the asset. [e4]
* **Order History:** This is the section that shows all transactions that took place in the past. 

## Crypto Exchanges
Cryptocurrency exchanges are online platforms where digital assets can be bought and sold. These exchanges allow users to exchange different cryptocurrencies, buy cryptocurrencies in exchange for traditional currencies, or sell their cryptocurrencies to other users.

### History of Crypto Exchanges
After Bitcoin emerged as the first cryptocurrency, platforms were required to trade them. In March 2010, the first cryptocurrency exchange, bitcoinmarket.com, appeared (it no longer exists). Following this, Mt.Gox was also released in July of the same year. Later, exchanges that were secure, user-friendly and included various cryptocurrencies were developed. Nowadays, there are many crypto exchanges and millions of investors trade on these platforms.

### Spot Markets in Crypto Exchange
In spot markets, investors can exchange cryptocurrencies (Bitcoin, Ethereum, etc.) for other cryptocurrencies or traditional currencies. These transactions are carried out on cryptocurrency exchanges. These markets operate 24/7. They are known for their high volatility and liquidity. [e5]

### Decentralized Exchanges (DEX)
Dex markets are similar to traditional exchanges but operate without a central intermediary. It allows investors to exchange crypto assets directly with each other. It does not store user funds, does not collect personal data about them and does not have servers. There is no authentication and no asset monitoring.

### Centralized Exchanges (CEX)
CEX markets have a central intermediary. Represents traditional cryptocurrency exchanges. It allows investors to buy and sell their assets through a platform. Investors store their assets in the exchange's wallets. Popular CEX exchanges include Binance. [e6]

### Decentralized Finance (DeFI)
It stands for decentralized finance. Instead of traditional finance, it is based on decentralized blockchain. DEFI includes elements such as cryptocurrencies, smart contracts and Decentralized Exchange (Dex) platforms.
Investors use their assets in lending, borrowing, swapping, staking and other financial transactions through DeFI platforms. [e7]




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

Algorithmic trading, also known as algo-trading, refers to the process of using computer algorithms to automate and execute trading strategies. These algorithms are designed to analyze market data, identify profitable opportunities, and execute trades at high speeds, which are often impossible for human traders to achieve manually. Algorithmic trading utilizes various quantitative models, statistical analysis, and mathematical computations to make informed decisions based on predetermined parameters and market conditions. The key advantage of algorithmic trading lies in its ability to swiftly process large volumes of data and execute trades without human intervention, thereby minimizing the impact of emotional and impulsive decision-making. This approach also enables traders to capitalize on even the slightest market inefficiencies and capture profitable opportunities in a timely manner.

In the AI-based grid trading strategy builder project, algorithmic trading plays a pivotal role in automating the execution of grid trading strategies based on predetermined rules and parameters. By integrating AI techniques, such as machine learning algorithms and deep learning models, the system can adapt to dynamic market conditions and continuously optimize the grid trading strategy for maximum profitability. Through the utilization of historical and real-time market data, the AI-based system can identify trends, patterns, and anomalies, enabling it to make data-driven decisions and adjust the grid trading parameters accordingly. Furthermore, the application of algorithmic trading in this project enhances the overall efficiency, accuracy, and speed of trade executions, while simultaneously mitigating risks and ensuring a more systematic and disciplined approach to trading in the cryptocurrency market.

## Grid Trading

Grid trading is a well-established trading strategy that has gained popularity among traders seeking to profit from market volatility. This strategy involves placing buy and sell orders at predetermined price levels, creating a grid-like pattern. 

Grid trading has a rich history dating back to manual trading strategies. It evolved from early attempts to exploit market fluctuations by traders who sought a systematic approach to trading. The progression from manual methods to automated grid trading systems represents a significant development in the strategy's evolution.

### Key Concepts
Grid trading is based on a set of fundamental concepts that are essential to understanding how this trading strategy operates effectively. These key concepts form the building blocks of grid trading and guide the decision-making process of traders and trading bots:

* Grid Spacing: Grid spacing, often referred to as grid interval or step size, is a critical concept in grid trading. It defines the price levels at which buy and sell orders are placed. Traders determine the spacing based on market conditions, volatility, and their risk tolerance. A smaller grid spacing means more frequent trades, while a larger spacing leads to fewer trades but potentially larger price ranges for profit.
* Order Placement: Grid trading involves the systematic placement of buy and sell orders at predetermined price levels. Orders are typically evenly spaced above and below the current market price. This systematic approach allows traders to take advantage of price fluctuations while maintaining a structured trading plan.
* Grid Size: The grid size, often referred to as the number of grid levels, determines the range of prices covered by the grid. It influences the total exposure of the trading strategy. A larger grid size covers a wider price range but may require more capital and can lead to larger drawdowns. Smaller grid sizes offer tighter control but may limit potential profits.
* Grid Direction: Grid trading can be implemented in different directions, depending on market expectations. The most common approaches include bidirectional grids (buy and sell orders on both sides of the market price) and unidirectional grids (buy or sell orders on only one side). The choice of grid direction depends on a trader's outlook on market direction and risk tolerance.
* Lot Sizing: Lot sizing, also known as position sizing, is the determination of the number of lots or contracts traded at each grid level. Proper lot sizing is crucial for managing risk and capital efficiently. Traders must strike a balance between maximizing profit potential and minimizing risk exposure.
* Grid Origination: Grid origination refers to the initial placement of buy and sell orders when starting a grid trading strategy. It can be based on current market conditions or specific technical indicators. Traders often adapt their grid origination to align with their market analysis and risk management strategy.
* Grid Depth: The depth of a grid refers to the number of price levels covered by the grid. Deeper grids involve more buy and sell orders and provide greater exposure to price movements. Traders must consider their risk tolerance and market conditions when deciding on the depth of their grid.

### Advantages of Grid Trading

Grid trading has gained popularity among traders due to several notable advantages:

* Consistent Returns in Ranging Markets
* Reduced Emotional Involvement
* Ability to Trade Multiple Assets Concurrently
* Enhanced Risk Control
* Potential for Compounding Returns
* Versatility in Market Conditions
* Reduced Market Timing Requirements
* Potential for Passive Income

### Disadvantages of Grid Trading

While grid trading has its merits and can be a profitable strategy in certain market conditions, it is not without its disadvantages. Traders need to be aware of these drawbacks to make informed decisions and effectively manage the risks associated with grid trading:

* Drawdown Risks
* Market Conditions
* Continuous Monitoring
* Capital Requirements
* Psychological Stress
* Over-Optimization
* Slippage and Latency
* Market Gaps
* Unpredictable Events

## Tools
In this section of the literature review, we will present the tools that can be utilized or are planned to be used in the implementation of the project. The pathway to design this project is as follows:
•	Programming Language Selection
•	Algorithm Development
•	Data Analysis and Management
•	Testing and Optimization
•	Security and Risk Management
•	APIs and SDKs 

### Programming Language Selection

The selection of an appropriate programming language holds paramount importance when embarking on an AI-based grid trading bot project. This decision profoundly impacts various facets of the project, including seamless integration with AI libraries, efficient speed and performance, code readability and ease of maintenance, compatibility with exchange APIs, effective processing of market data, robust security measures, and the availability of a rich set of development tools. Making an informed choice in programming language selection thus becomes pivotal for the successful and streamlined execution of the AI-based grid trading bot project. An AI-based grid trading bot project can be implemented using a variety of programming languages. Some of the notable options include: [k1]

#### A)	Python

**1)	Rich Library and Workspace Support:** Python offers a rich collection of libraries that facilitate the analysis, processing, and visualization of data used in crypto trading. Considering the scope and objectives of the project, a variety of Python libraries can significantly enhance the development of tools and applications aligned with the grid trading strategy in the cryptocurrency market:


**•	ccxt:** This comprehensive library facilitates the integration of various cryptocurrency exchange APIs, including Binance, Bitfinex, and others. Its extensive features enable efficient order management, real-time market data retrieval, and analysis, crucial for making informed trading decisions.

**•	Backtrader:** With its extensive backtesting capabilities, Backtrader empowers the system to simulate trading strategies using historical data, optimize parameters, and evaluate the potential profitability of the grid trading approach. Its flexibility allows for the customization of trading strategies, catering to the complexities of the cryptocurrency market.

**•	TA-Lib (Technical Analysis Library):** TA-Lib provides an array of technical indicators such as Moving Averages, RSI (Relative Strength Index), and MACD (Moving Average Convergence Divergence), essential for market trend analysis and identification of potential buying or selling opportunities. Its integration enhances the system's ability to adapt to dynamic market conditions and adjust the grid trading strategy accordingly.

**•	PyAlgoTrade:** With its algorithmic trading capabilities, PyAlgoTrade facilitates the automatic execution of buy/sell orders, position tracking, and portfolio management. Its event-driven architecture allows for the efficient handling of market events, enabling the system to respond swiftly to changes in market conditions and execute trades based on predefined parameters.

**•	Dash and Flask:** These libraries enable the creation of user-friendly and interactive interfaces, such as command-line tools and web-based dashboards. Leveraging these libraries, the team can develop intuitive monitoring and management tools, providing real-time insights into market trends, order executions, and portfolio performance, thereby facilitating informed decision-making.

**•	NumPy and Pandas:** These fundamental data manipulation libraries offer extensive support for data analysis, manipulation, and preprocessing. Their efficient handling of large datasets and array operations enables the system to process market data effectively, identify patterns, and derive meaningful insights crucial for optimizing the grid trading strategy.

**•	Scikit-learn:** Integration of Scikit-learn can empower the system to leverage machine learning models for market trend prediction, price forecasting, and risk assessment. By implementing various supervised and unsupervised learning algorithms, the system can adapt to dynamic market conditions, improve decision-making accuracy, and optimize the grid trading parameters in response to changing market dynamics. [k2]


**2)	Binance API Integration:** Python provides libraries compatible with the APIs of Binance and other crypto exchanges. This integration facilitates the automatic implementation of crypto trading strategies and efficient processing of data. It simplifies functions such as placing buy/sell orders, tracking transactions, and analyzing market movements.

**3)	Simplicity and Readability:** Python's simple and understandable syntax facilitates comprehension for team members working on different stages of the project. It strengthens collaboration within the team and enhances the project's overall efficiency.


**4)	Rapid Prototyping:** Python is well-suited for rapid prototyping, enabling quick testing of new trading strategies and swift implementation of ideas. This capability can shorten the project timeline and offer a more effective development process.

**5)	Compatibility and Flexibility:** Python seamlessly integrates with different systems and works compatibly with other languages. This aids in the seamless integration of various project components and enables flexible adjustments to meet project requirements. Moreover, Python's ability to operate on various platforms and its support from a large user base can help the project team reach a broader audience.




Alongside all the advantages that can contribute to this project, choosing Python as the programming language also entails some notable disadvantages. Here are some significant drawbacks:

**1)	Performance Limitations:** Python can be slower compared to lower-level languages, particularly in tasks involving intensive computation or large-scale data processing.

**2)	Mobile App Development Challenges:** Python may not be the most preferred language for mobile app development, as it may not offer the same performance optimization as some other languages specifically designed for mobile platforms.

**3)	Debugging and Maintenance Complexities:** Python's dynamically typed nature and extensive flexibility might introduce challenges in debugging and maintaining large-scale projects, potentially impacting the overall project robustness.

**4)	Security Concerns:** Python might introduce security challenges, especially in web application development, as certain coding practices can lead to vulnerabilities and risks.

**5)	Resource Intensiveness in Mobile Devices:** Python's resource-intensive nature on mobile devices can lead to performance issues, especially on devices with limited resources, which might affect the user experience.

#### B)	JavaScript

**1)	Abundant Web Development Resources:** JavaScript is widely recognized for its extensive use in web development, offering a diverse range of libraries and frameworks for creating interactive and user-friendly web interfaces. For this crypto trading bot project, JavaScript can leverage its robust capabilities to develop responsive and dynamic web-based tools that facilitate efficient monitoring and management of trading activities.

**2)	Node.js for Backend Support:** Leveraging Node.js, a JavaScript runtime environment, can provide the project with a robust backend support system. Its event-driven architecture and non-blocking I/O operations enable efficient data processing, real-time updates, and seamless integration with various data sources, essential for effective market analysis and automated trading execution.

**3)	Asynchronous Programming:** JavaScript's asynchronous programming model allows for the execution of multiple operations simultaneously, enhancing the system's responsiveness and performance. This feature is particularly advantageous for handling real-time market data updates and ensuring swift execution of trading orders based on dynamic market conditions.

**4)	Frontend Development Flexibility:** JavaScript, combined with popular frontend frameworks like React.js or Angular, facilitates the development of dynamic and responsive user interfaces, essential for providing traders with intuitive dashboards, customizable trading tools, and real-time market insights.

While JavaScript offers numerous advantages for web-based applications and frontend development, it also presents certain limitations and considerations:

**1)	Performance Constraints:** JavaScript's performance may be comparatively slower than lower-level languages, especially in tasks that involve complex computations or large-scale data processing, potentially affecting the system's real-time data analysis and trade execution capabilities.

**2)	Security Vulnerabilities:** JavaScript's client-side execution model can expose applications to security vulnerabilities if not implemented with appropriate security measures. Cross-site scripting (XSS) attacks and other security threats are potential risks that require thorough consideration and diligent coding practices.

**3)	Limited Mobile Development Scope:** While JavaScript is compatible with mobile development frameworks such as React Native and Ionic, it may face constraints in terms of performance optimization and native functionality integration, which can impact the overall user experience and responsiveness of the trading application.

**4)	Debugging Complexity:** JavaScript's loosely typed nature can introduce challenges in debugging and maintaining large-scale applications, necessitating meticulous testing and debugging practices to ensure the reliability and stability of the trading system.

#### C)	Java

**1)	Robust Ecosystem and Cross-Platform Support:** Java boasts a robust ecosystem with a wide array of libraries, frameworks, and tools that facilitate the development of scalable and cross-platform applications. In the context of this crypto trading bot project, Java can harness its rich set of libraries for data processing, algorithm implementation, and system integration, ensuring the efficient execution of trading strategies and comprehensive market analysis.

**2)	High Performance and Scalability:** Java's efficient virtual machine (JVM) and robust multi-threading capabilities enable the system to handle complex computations, large datasets, and high-frequency trading operations seamlessly. Its scalability ensures the system's adaptability to evolving market dynamics and the management of multiple trading activities concurrently.

**3)	Enterprise-Grade Security Features:** Java's built-in security features, including its robust authentication mechanisms, access controls, and encryption libraries, provide a secure environment for developing and deploying mission-critical financial applications. Java's emphasis on security compliance and its ability to mitigate potential vulnerabilities make it a reliable choice for implementing secure and compliant trading solutions.


**4)	Versatile Integration Capabilities:** Java's seamless integration with various APIs, databases, and external systems facilitates the efficient exchange of data, real-time market updates, and streamlined order execution. Its compatibility with popular messaging protocols and financial data feeds enables the system to access real-time market data and execute trades with minimal latency and data loss.

While Java offers numerous advantages for building robust and secure trading applications, certain considerations should be taken into account:

**1)	Development Complexity:** Java, as a statically typed language, may involve a more verbose syntax and a steeper learning curve compared to dynamically typed languages. Ensuring proficient Java programming skills within the project team is essential for maintaining code quality and optimizing the system's performance.

**2)	Memory Management Overhead:** Java's automatic memory management through garbage collection can introduce occasional performance overhead, particularly in latency-sensitive applications. Implementing efficient memory management strategies and optimizing resource utilization are crucial for ensuring the system's responsiveness and stability.

**3)	Longer Development Cycle:** Java's strict adherence to coding standards and comprehensive testing practices may contribute to a longer development cycle compared to other languages. Prioritizing thorough testing, code reviews, and quality assurance processes is imperative for delivering a reliable and high-performance trading system.

#### D)	C++

**1)	High-Performance Computing Capabilities:** C++ excels in performance-critical applications, leveraging its efficient memory management and low-level hardware control. With its robust computational capabilities and minimal runtime overhead, C++ enables the development of high-frequency trading systems that can process large datasets and execute complex trading algorithms with low latency.

**2)	Extensive Standard Library and Frameworks:** C++ offers an extensive standard library and a variety of specialized frameworks for financial analysis and algorithmic trading. Libraries such as Boost and QuantLib provide a rich set of functionalities for mathematical computations, statistical analysis, and the implementation of advanced trading strategies, enhancing the system's analytical capabilities and trade execution efficiency.

Despite its numerous advantages, C++ presents certain challenges that should be considered:

**1)	 Complexity and Development Time:** C++'s complex syntax and memory management require meticulous attention to detail and advanced programming expertise. Developing and maintaining C++ applications may involve a longer development cycle compared to higher-level languages, emphasizing the importance of rigorous testing and code optimization practices.

**2)	Platform Compatibility and Portability:** While C++ offers excellent performance and system-level control, ensuring cross-platform compatibility and portability may require additional effort and considerations. Implementing robust cross-platform development practices and thorough testing across different environments are essential for delivering a seamless and reliable trading system across various platforms and operating systems.

### Algorithm Development

The algorithm development phase is a critical component of the project, focusing on the design, implementation, and refinement of the grid trading strategy to ensure effective and profitable trading operations in the cryptocurrency market. This phase involves several intricate steps aimed at creating a robust and adaptive algorithm tailored to the specific objectives outlined in the project description. Strategy Formulation initiates the process with a comprehensive analysis of the grid trading strategy's core principles and objectives, defining specific parameters, risk management protocols, and market indicators. Code Architecture Design emphasizes creating a well-structured and modular code architecture for scalability and maintainability, enabling seamless integration with external APIs and data sources. Backtesting and Validation entail rigorous evaluation under historical market conditions to optimize parameter configurations and benchmark performance. Real-Time Market Integration facilitates live trading operations and dynamic decision-making based on up-to-date market trends and price fluctuations, ensuring timely order execution and position management. Adaptive Strategy Refinement includes continuous monitoring and dynamic adjustments to adapt to evolving market dynamics, optimizing trading strategies and response mechanisms. Risk Management Protocols are integrated within the algorithm to mitigate potential financial risks, minimizing exposure to market volatility and safeguarding the trading portfolio against adverse market conditions. [k3]

### Data Analysis and Management

The Data Analysis and Management phase involves the compilation, analysis, processing, and management of market data used within the project, crucial for supporting data-driven decision-making processes and optimizing trading strategies based on data. Identification of Data Sources entails determining market data sources, often utilizing exchange APIs such as Binance and custom data providers. Data Processing and Cleaning involve utilizing Python's Pandas library for tasks like data transformation and cleaning, while Data Analytics Applications involve using visualization libraries like Matplotlib and Seaborn for graphical representation and statistical packages for various analyses. Data Storage and Backup operations can utilize SQL-based database management systems (DBMS) such as MySQL, PostgreSQL, and NoSQL databases, with regular backup procedures enhancing data security. Data Security and Privacy measures can be implemented using encryption algorithms and security protocols to ensure data protection within the project. [k4]

### Testing and Optimization

The Testing and Optimization phase is pivotal for evaluating and enhancing the grid trading strategy's performance. Backtesting Strategies use historical data, employing Python libraries like Backtrader and Zipline. Performance Metrics and Analysis, including metrics like Sharpe ratio and maximum drawdown, guide decision-making. Parameter Optimization fine-tunes strategy parameters using algorithms like genetic algorithms or particle swarm optimization. Stress Testing evaluates system robustness under extreme conditions, informing risk management. Iterative Refinement continuously improves the algorithm by addressing weaknesses for enhanced adaptability and profitability. [k5]

### Security and Risk Management

Security and Risk Management in cryptocurrency projects involves robust measures such as data encryption, privacy protocols, access control, and authorization. Vulnerability assessments and penetration testing identify weaknesses, while disaster recovery and contingency planning ensure business continuity. Compliance with regulatory standards like GDPR and AML/KYC enhances credibility and mitigates legal risks. [k6]

## Conclusion

In conclusion, this paper has traversed the intricate terrain of AI-based grid trading strategies within financial markets, elucidating key concepts, advantages, and disadvantages. The historical evolution of spot markets, the transformative impact of crypto exchanges and decentralized finance, and the dynamics of derivatives markets have been explored. The symbiotic relationship between cryptocurrencies and futures contracts, particularly perpetual futures, has been highlighted, emphasizing their significance in risk management. The investigation into trading indicators has provided insights into their historical development, types, and applications. As algorithmic trading gains prominence, the analysis of grid trading offers a valuable perspective, contributing to the ongoing discourse on innovative financial strategies.

## References
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Word.Document>
<meta name=Generator content="Microsoft Word 15">
<meta name=Originator content="Microsoft Word 15">
<link rel=File-List
href="file:///C:/Users/FATIH~1.CIN/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--[if gte mso 9]><xml>
 <o:OfficeDocumentSettings>
  <o:AllowPNG/>
 </o:OfficeDocumentSettings>
</xml><![endif]-->
<link rel=themeData
href="file:///C:/Users/FATIH~1.CIN/AppData/Local/Temp/msohtmlclip1/01/clip_themedata.thmx">
<link rel=colorSchemeMapping
href="file:///C:/Users/FATIH~1.CIN/AppData/Local/Temp/msohtmlclip1/01/clip_colorschememapping.xml">
<!--[if gte mso 9]><xml>
 <w:WordDocument>
  <w:View>Normal</w:View>
  <w:Zoom>0</w:Zoom>
  <w:TrackMoves/>
  <w:TrackFormatting/>
  <w:HyphenationZone>21</w:HyphenationZone>
  <w:PunctuationKerning/>
  <w:ValidateAgainstSchemas/>
  <w:SaveIfXMLInvalid>false</w:SaveIfXMLInvalid>
  <w:IgnoreMixedContent>false</w:IgnoreMixedContent>
  <w:AlwaysShowPlaceholderText>false</w:AlwaysShowPlaceholderText>
  <w:DoNotPromoteQF/>
  <w:LidThemeOther>TR</w:LidThemeOther>
  <w:LidThemeAsian>X-NONE</w:LidThemeAsian>
  <w:LidThemeComplexScript>X-NONE</w:LidThemeComplexScript>
  <w:Compatibility>
   <w:BreakWrappedTables/>
   <w:SnapToGridInCell/>
   <w:WrapTextWithPunct/>
   <w:UseAsianBreakRules/>
   <w:DontGrowAutofit/>
   <w:SplitPgBreakAndParaMark/>
   <w:EnableOpenTypeKerning/>
   <w:DontFlipMirrorIndents/>
   <w:OverrideTableStyleHps/>
  </w:Compatibility>
  <m:mathPr>
   <m:mathFont m:val="Cambria Math"/>
   <m:brkBin m:val="before"/>
   <m:brkBinSub m:val="&#45;-"/>
   <m:smallFrac m:val="off"/>
   <m:dispDef/>
   <m:lMargin m:val="0"/>
   <m:rMargin m:val="0"/>
   <m:defJc m:val="centerGroup"/>
   <m:wrapIndent m:val="1440"/>
   <m:intLim m:val="subSup"/>
   <m:naryLim m:val="undOvr"/>
  </m:mathPr></w:WordDocument>
</xml><![endif]--><!--[if gte mso 9]><xml>
 <w:LatentStyles DefLockedState="false" DefUnhideWhenUsed="false"
  DefSemiHidden="false" DefQFormat="false" DefPriority="99"
  LatentStyleCount="376">
  <w:LsdException Locked="false" Priority="0" QFormat="true" Name="Normal"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 1"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 2"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 3"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 4"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 5"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 6"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 7"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 8"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 9"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 1"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 2"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 3"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 4"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 5"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 6"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 7"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 8"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="header"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footer"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index heading"/>
  <w:LsdException Locked="false" Priority="35" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="caption"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of figures"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope return"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="line number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="page number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of authorities"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="macro"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="toa heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 5"/>
  <w:LsdException Locked="false" Priority="10" QFormat="true" Name="Title"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Closing"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Signature"/>
  <w:LsdException Locked="false" Priority="1" SemiHidden="true"
   UnhideWhenUsed="true" Name="Default Paragraph Font"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Message Header"/>
  <w:LsdException Locked="false" Priority="11" QFormat="true" Name="Subtitle"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Salutation"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Date"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Note Heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Block Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Hyperlink"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="FollowedHyperlink"/>
  <w:LsdException Locked="false" Priority="22" QFormat="true" Name="Strong"/>
  <w:LsdException Locked="false" Priority="20" QFormat="true" Name="Emphasis"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Document Map"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Plain Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="E-mail Signature"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Top of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Bottom of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal (Web)"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Acronym"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Cite"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Code"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Definition"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Keyboard"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Preformatted"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Sample"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Typewriter"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Variable"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Table"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation subject"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="No List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Contemporary"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Elegant"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Professional"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Balloon Text"/>
  <w:LsdException Locked="false" Priority="39" Name="Table Grid"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Theme"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Placeholder Text"/>
  <w:LsdException Locked="false" Priority="1" QFormat="true" Name="No Spacing"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 1"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 1"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Revision"/>
  <w:LsdException Locked="false" Priority="34" QFormat="true"
   Name="List Paragraph"/>
  <w:LsdException Locked="false" Priority="29" QFormat="true" Name="Quote"/>
  <w:LsdException Locked="false" Priority="30" QFormat="true"
   Name="Intense Quote"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 1"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 1"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 2"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 2"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 2"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 3"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 3"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 3"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 4"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 4"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 4"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 5"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 5"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 5"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 6"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 6"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 6"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="19" QFormat="true"
   Name="Subtle Emphasis"/>
  <w:LsdException Locked="false" Priority="21" QFormat="true"
   Name="Intense Emphasis"/>
  <w:LsdException Locked="false" Priority="31" QFormat="true"
   Name="Subtle Reference"/>
  <w:LsdException Locked="false" Priority="32" QFormat="true"
   Name="Intense Reference"/>
  <w:LsdException Locked="false" Priority="33" QFormat="true" Name="Book Title"/>
  <w:LsdException Locked="false" Priority="37" SemiHidden="true"
   UnhideWhenUsed="true" Name="Bibliography"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="TOC Heading"/>
  <w:LsdException Locked="false" Priority="41" Name="Plain Table 1"/>
  <w:LsdException Locked="false" Priority="42" Name="Plain Table 2"/>
  <w:LsdException Locked="false" Priority="43" Name="Plain Table 3"/>
  <w:LsdException Locked="false" Priority="44" Name="Plain Table 4"/>
  <w:LsdException Locked="false" Priority="45" Name="Plain Table 5"/>
  <w:LsdException Locked="false" Priority="40" Name="Grid Table Light"/>
  <w:LsdException Locked="false" Priority="46" Name="Grid Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="Grid Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="Grid Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="46" Name="List Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="List Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="List Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Mention"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Smart Hyperlink"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Hashtag"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Unresolved Mention"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Smart Link"/>
 </w:LatentStyles>
</xml><![endif]-->
<style>
<!--
 /* Font Definitions */
 @font-face
	{font-family:"Cambria Math";
	panose-1:2 4 5 3 5 4 6 3 2 4;
	mso-font-charset:162;
	mso-generic-font-family:roman;
	mso-font-pitch:variable;
	mso-font-signature:-536869121 1107305727 33554432 0 415 0;}
@font-face
	{font-family:Calibri;
	panose-1:2 15 5 2 2 2 4 3 2 4;
	mso-font-charset:162;
	mso-generic-font-family:swiss;
	mso-font-pitch:variable;
	mso-font-signature:-469750017 -1073732485 9 0 511 0;}
 /* Style Definitions */
 p.MsoNormal, li.MsoNormal, div.MsoNormal
	{mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-parent:"";
	margin-top:0cm;
	margin-right:0cm;
	margin-bottom:8.0pt;
	margin-left:0cm;
	line-height:107%;
	mso-pagination:widow-orphan;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-fareast-font-family:Calibri;
	mso-fareast-theme-font:minor-latin;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:"Times New Roman";
	mso-bidi-theme-font:minor-bidi;
	mso-font-kerning:1.0pt;
	mso-ligatures:standardcontextual;
	mso-fareast-language:EN-US;}
p.MsoBibliography, li.MsoBibliography, div.MsoBibliography
	{mso-style-priority:37;
	mso-style-next:Normal;
	margin-top:0cm;
	margin-right:0cm;
	margin-bottom:8.0pt;
	margin-left:0cm;
	line-height:107%;
	mso-pagination:widow-orphan;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-fareast-font-family:Calibri;
	mso-fareast-theme-font:minor-latin;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:"Times New Roman";
	mso-bidi-theme-font:minor-bidi;
	mso-font-kerning:1.0pt;
	mso-ligatures:standardcontextual;
	mso-fareast-language:EN-US;}
.MsoChpDefault
	{mso-style-type:export-only;
	mso-default-props:yes;
	font-family:"Calibri",sans-serif;
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-fareast-font-family:Calibri;
	mso-fareast-theme-font:minor-latin;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:"Times New Roman";
	mso-bidi-theme-font:minor-bidi;
	mso-fareast-language:EN-US;}
.MsoPapDefault
	{mso-style-type:export-only;
	margin-bottom:8.0pt;
	line-height:107%;}
@page WordSection1
	{size:612.0pt 792.0pt;
	margin:70.85pt 70.85pt 70.85pt 70.85pt;
	mso-header-margin:35.4pt;
	mso-footer-margin:35.4pt;
	mso-paper-source:0;}
div.WordSection1
	{page:WordSection1;}
-->
</style>
<!--[if gte mso 10]>
<style>
 /* Style Definitions */
 table.MsoNormalTable
	{mso-style-name:"Normal Tablo";
	mso-tstyle-rowband-size:0;
	mso-tstyle-colband-size:0;
	mso-style-noshow:yes;
	mso-style-priority:99;
	mso-style-parent:"";
	mso-padding-alt:0cm 5.4pt 0cm 5.4pt;
	mso-para-margin-top:0cm;
	mso-para-margin-right:0cm;
	mso-para-margin-bottom:8.0pt;
	mso-para-margin-left:0cm;
	line-height:107%;
	mso-pagination:widow-orphan;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:"Times New Roman";
	mso-bidi-theme-font:minor-bidi;
	mso-font-kerning:1.0pt;
	mso-ligatures:standardcontextual;
	mso-fareast-language:EN-US;}
</style>
<![endif]-->
</head>

<body lang=TR style='tab-interval:35.4pt;word-wrap:break-word'>
<!--StartFragment-->


[e1] | [Çevrimiçi].   Available:   https://corporatefinanceinstitute.com/resources/career-map/sell-side/capital-markets/spot-market/.
-- | --




<!--EndFragment-->
</body>

</html>

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Word.Document>
<meta name=Generator content="Microsoft Word 15">
<meta name=Originator content="Microsoft Word 15">
<link rel=File-List
href="file:///C:/Users/FATIH~1.CIN/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--[if gte mso 9]><xml>
 <o:OfficeDocumentSettings>
  <o:AllowPNG/>
 </o:OfficeDocumentSettings>
</xml><![endif]-->
<link rel=themeData
href="file:///C:/Users/FATIH~1.CIN/AppData/Local/Temp/msohtmlclip1/01/clip_themedata.thmx">
<link rel=colorSchemeMapping
href="file:///C:/Users/FATIH~1.CIN/AppData/Local/Temp/msohtmlclip1/01/clip_colorschememapping.xml">
<!--[if gte mso 9]><xml>
 <w:WordDocument>
  <w:View>Normal</w:View>
  <w:Zoom>0</w:Zoom>
  <w:TrackMoves/>
  <w:TrackFormatting/>
  <w:HyphenationZone>21</w:HyphenationZone>
  <w:PunctuationKerning/>
  <w:ValidateAgainstSchemas/>
  <w:SaveIfXMLInvalid>false</w:SaveIfXMLInvalid>
  <w:IgnoreMixedContent>false</w:IgnoreMixedContent>
  <w:AlwaysShowPlaceholderText>false</w:AlwaysShowPlaceholderText>
  <w:DoNotPromoteQF/>
  <w:LidThemeOther>TR</w:LidThemeOther>
  <w:LidThemeAsian>X-NONE</w:LidThemeAsian>
  <w:LidThemeComplexScript>X-NONE</w:LidThemeComplexScript>
  <w:Compatibility>
   <w:BreakWrappedTables/>
   <w:SnapToGridInCell/>
   <w:WrapTextWithPunct/>
   <w:UseAsianBreakRules/>
   <w:DontGrowAutofit/>
   <w:SplitPgBreakAndParaMark/>
   <w:EnableOpenTypeKerning/>
   <w:DontFlipMirrorIndents/>
   <w:OverrideTableStyleHps/>
  </w:Compatibility>
  <m:mathPr>
   <m:mathFont m:val="Cambria Math"/>
   <m:brkBin m:val="before"/>
   <m:brkBinSub m:val="&#45;-"/>
   <m:smallFrac m:val="off"/>
   <m:dispDef/>
   <m:lMargin m:val="0"/>
   <m:rMargin m:val="0"/>
   <m:defJc m:val="centerGroup"/>
   <m:wrapIndent m:val="1440"/>
   <m:intLim m:val="subSup"/>
   <m:naryLim m:val="undOvr"/>
  </m:mathPr></w:WordDocument>
</xml><![endif]--><!--[if gte mso 9]><xml>
 <w:LatentStyles DefLockedState="false" DefUnhideWhenUsed="false"
  DefSemiHidden="false" DefQFormat="false" DefPriority="99"
  LatentStyleCount="376">
  <w:LsdException Locked="false" Priority="0" QFormat="true" Name="Normal"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 1"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 2"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 3"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 4"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 5"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 6"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 7"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 8"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 9"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 1"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 2"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 3"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 4"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 5"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 6"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 7"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 8"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="header"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footer"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index heading"/>
  <w:LsdException Locked="false" Priority="35" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="caption"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of figures"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope return"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="line number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="page number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of authorities"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="macro"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="toa heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 5"/>
  <w:LsdException Locked="false" Priority="10" QFormat="true" Name="Title"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Closing"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Signature"/>
  <w:LsdException Locked="false" Priority="1" SemiHidden="true"
   UnhideWhenUsed="true" Name="Default Paragraph Font"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Message Header"/>
  <w:LsdException Locked="false" Priority="11" QFormat="true" Name="Subtitle"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Salutation"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Date"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Note Heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Block Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Hyperlink"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="FollowedHyperlink"/>
  <w:LsdException Locked="false" Priority="22" QFormat="true" Name="Strong"/>
  <w:LsdException Locked="false" Priority="20" QFormat="true" Name="Emphasis"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Document Map"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Plain Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="E-mail Signature"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Top of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Bottom of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal (Web)"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Acronym"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Cite"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Code"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Definition"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Keyboard"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Preformatted"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Sample"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Typewriter"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Variable"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Table"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation subject"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="No List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Contemporary"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Elegant"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Professional"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Balloon Text"/>
  <w:LsdException Locked="false" Priority="39" Name="Table Grid"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Theme"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Placeholder Text"/>
  <w:LsdException Locked="false" Priority="1" QFormat="true" Name="No Spacing"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 1"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 1"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Revision"/>
  <w:LsdException Locked="false" Priority="34" QFormat="true"
   Name="List Paragraph"/>
  <w:LsdException Locked="false" Priority="29" QFormat="true" Name="Quote"/>
  <w:LsdException Locked="false" Priority="30" QFormat="true"
   Name="Intense Quote"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 1"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 1"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 2"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 2"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 2"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 3"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 3"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 3"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 4"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 4"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 4"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 5"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 5"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 5"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 6"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 6"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 6"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="19" QFormat="true"
   Name="Subtle Emphasis"/>
  <w:LsdException Locked="false" Priority="21" QFormat="true"
   Name="Intense Emphasis"/>
  <w:LsdException Locked="false" Priority="31" QFormat="true"
   Name="Subtle Reference"/>
  <w:LsdException Locked="false" Priority="32" QFormat="true"
   Name="Intense Reference"/>
  <w:LsdException Locked="false" Priority="33" QFormat="true" Name="Book Title"/>
  <w:LsdException Locked="false" Priority="37" SemiHidden="true"
   UnhideWhenUsed="true" Name="Bibliography"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="TOC Heading"/>
  <w:LsdException Locked="false" Priority="41" Name="Plain Table 1"/>
  <w:LsdException Locked="false" Priority="42" Name="Plain Table 2"/>
  <w:LsdException Locked="false" Priority="43" Name="Plain Table 3"/>
  <w:LsdException Locked="false" Priority="44" Name="Plain Table 4"/>
  <w:LsdException Locked="false" Priority="45" Name="Plain Table 5"/>
  <w:LsdException Locked="false" Priority="40" Name="Grid Table Light"/>
  <w:LsdException Locked="false" Priority="46" Name="Grid Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="Grid Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="Grid Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="46" Name="List Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="List Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="List Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Mention"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Smart Hyperlink"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Hashtag"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Unresolved Mention"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Smart Link"/>
 </w:LatentStyles>
</xml><![endif]-->
<style>
<!--
 /* Font Definitions */
 @font-face
	{font-family:"Cambria Math";
	panose-1:2 4 5 3 5 4 6 3 2 4;
	mso-font-charset:162;
	mso-generic-font-family:roman;
	mso-font-pitch:variable;
	mso-font-signature:-536869121 1107305727 33554432 0 415 0;}
@font-face
	{font-family:Calibri;
	panose-1:2 15 5 2 2 2 4 3 2 4;
	mso-font-charset:162;
	mso-generic-font-family:swiss;
	mso-font-pitch:variable;
	mso-font-signature:-469750017 -1073732485 9 0 511 0;}
 /* Style Definitions */
 p.MsoNormal, li.MsoNormal, div.MsoNormal
	{mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-parent:"";
	margin-top:0cm;
	margin-right:0cm;
	margin-bottom:8.0pt;
	margin-left:0cm;
	line-height:107%;
	mso-pagination:widow-orphan;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-fareast-font-family:Calibri;
	mso-fareast-theme-font:minor-latin;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:"Times New Roman";
	mso-bidi-theme-font:minor-bidi;
	mso-font-kerning:1.0pt;
	mso-ligatures:standardcontextual;
	mso-fareast-language:EN-US;}
p.MsoBibliography, li.MsoBibliography, div.MsoBibliography
	{mso-style-priority:37;
	mso-style-next:Normal;
	margin-top:0cm;
	margin-right:0cm;
	margin-bottom:8.0pt;
	margin-left:0cm;
	line-height:107%;
	mso-pagination:widow-orphan;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-fareast-font-family:Calibri;
	mso-fareast-theme-font:minor-latin;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:"Times New Roman";
	mso-bidi-theme-font:minor-bidi;
	mso-font-kerning:1.0pt;
	mso-ligatures:standardcontextual;
	mso-fareast-language:EN-US;}
.MsoChpDefault
	{mso-style-type:export-only;
	mso-default-props:yes;
	font-family:"Calibri",sans-serif;
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-fareast-font-family:Calibri;
	mso-fareast-theme-font:minor-latin;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:"Times New Roman";
	mso-bidi-theme-font:minor-bidi;
	mso-fareast-language:EN-US;}
.MsoPapDefault
	{mso-style-type:export-only;
	margin-bottom:8.0pt;
	line-height:107%;}
@page WordSection1
	{size:612.0pt 792.0pt;
	margin:70.85pt 70.85pt 70.85pt 70.85pt;
	mso-header-margin:35.4pt;
	mso-footer-margin:35.4pt;
	mso-paper-source:0;}
div.WordSection1
	{page:WordSection1;}
-->
</style>
<!--[if gte mso 10]>
<style>
 /* Style Definitions */
 table.MsoNormalTable
	{mso-style-name:"Normal Tablo";
	mso-tstyle-rowband-size:0;
	mso-tstyle-colband-size:0;
	mso-style-noshow:yes;
	mso-style-priority:99;
	mso-style-parent:"";
	mso-padding-alt:0cm 5.4pt 0cm 5.4pt;
	mso-para-margin-top:0cm;
	mso-para-margin-right:0cm;
	mso-para-margin-bottom:8.0pt;
	mso-para-margin-left:0cm;
	line-height:107%;
	mso-pagination:widow-orphan;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:"Times New Roman";
	mso-bidi-theme-font:minor-bidi;
	mso-font-kerning:1.0pt;
	mso-ligatures:standardcontextual;
	mso-fareast-language:EN-US;}
</style>
<![endif]-->
</head>

<body lang=TR style='tab-interval:35.4pt;word-wrap:break-word'>
<!--StartFragment-->


[e1] | [Çevrimiçi].   Available:   https://corporatefinanceinstitute.com/resources/career-map/sell-side/capital-markets/spot-market/.
-- | --
[e2] | [Çevrimiçi].   Available: https://en.wikipedia.org/wiki/Order_(exchange).
[e3] | [Çevrimiçi].   Available: https://en.wikipedia.org/wiki/Order_book.
[e4] | [Çevrimiçi].   Available: https://en.wikipedia.org/wiki/Order_(exchange).
[e5] | [Çevrimiçi].   Available: https://en.wikipedia.org/wiki/Cryptocurrency_exchange.
[e6] | [Çevrimiçi].   Available:   https://medium.com/sciecon-innovate/dynamics-of-centralized-and-decentralized-cryptocurrency-exchanges-83f777023609.
[e7] | [Çevrimiçi].   Available:   https://philippsandner.medium.com/decentralized-finance-a-systematic-literature-review-and-research-directions-fb3ce59bebda.
  |  



<!--EndFragment-->
</body>

</html>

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
[a1] | J. C. Hull, "Options, Futures, and Other Derivatives," 10th ed., Pearson, 2017.
[a2] | R. W. Kolb, "Futures, Options, and Swaps," 5th ed., Wiley, 2015.
[a3] | B. B. Anderson ve R. J. Sweeney, "Futures Markets: Operations and Management," 2nd ed., CRC Press, 2008.
[a4] | L. G. McMillan, "Options as a strategic investment," Penguin, 2002.
[a5] | H. Song ve S. Yam, "An Empirical Analysis of Cryptocurrency Perpetual Swaps," https://ssrn.com/abstract=3477270
[a6] | A. Darr, "A Comprehensive Guide to Perpetual Swaps: A New Derivative Product," Medium, https://medium.com/ledgerx/a-comprehensive-guide-to-perpetual-swaps-a-new-derivative-product-652e0e1d6a2d
[k1] | DevTeam. "Build a Crypto Trading Bot." DevTeam.Space. Available: https://www.devteam.space/blog/build-a-crypto-trading-bot/
[k2] | ActiveState. "How to Build an Algorithmic Trading Bot." ActiveState Blog. Available: https://www.activestate.com/blog/how-to-build-an-algorithmic-trading-bot 
[k3] | Financial Modelling & Algorithmic Trading. "How to Build a Trading Bot." YouTube. Available: https://www.youtube.com/watch?v=WcfKaZL4vpA
[k4] | Yellow Systems. "How to Build a Trading Bot." Yellow Systems Blog. Available: https://yellow.systems/blog/how-to-build-a-trading-bot
[k5] | Procoders. "How to Create a Crypto Trading Bot." Procoders Blog. Available: https://procoders.tech/blog/how-to-create-a-crypto-trading-bot
[k6] | Shankar, Rakesh. "How to Code Your Own Algo Trading Robot." Investopedia. Available: https://www.investopedia.com/articles/active-trading/081315/how-code-your-own-algo-trading-robot.asp
</html>