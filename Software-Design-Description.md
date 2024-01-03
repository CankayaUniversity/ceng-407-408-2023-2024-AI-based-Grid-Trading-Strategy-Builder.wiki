# Software Design Description
## 1. Introduction
### 1.1. Purpose

The purpose of this document is to provide a comprehensive blueprint for the development and implementation of the "AI-Based Grid Trading Strategy Builder" software. This document aims to guide the project team, including developers, architects, and testers, through a detailed design process, ensuring that the final product aligns with the specified requirements and objectives. It serves as a technical roadmap, outlining the system's architecture, components, and interactions, thereby facilitating efficient and effective development. Additionally, this document assists in maintaining a clear understanding of the project's design principles for future reference and updates, ensuring scalability and adaptability of the software to evolving market needs and technological advancements. The SDD plays a crucial role in aligning the development process with the strategic goals of the project, emphasizing reliability, user experience, and advanced algorithmic solutions for optimizing cryptocurrency trading strategies.

### 1.2. Definitions and Acronyms

* AI (Artificial Intelligence): A branch of computer science dealing with the simulation of intelligent behavior in computers.
* API (Application Programming Interface): A set of routines, protocols, and tools for building software applications, specifying how software components should interact.
* Binance: A global cryptocurrency exchange platform.
* Grid Trading: A quantitative trading strategy that automatically places buy and sell orders at predetermined intervals around a set price.
* Genetic Algorithm: An optimization technique based on the principles of genetics and natural selection, used to solve complex problems by iteratively selecting, combining, and mutating candidate solutions.
* UI (User Interface): The space where interactions between humans and machines occur.
* UX (User Experience): The overall experience of a person using a product, especially in terms of how easy or pleasing it is to use.

## 2. System Overview
### 2.1. System Context and Design

The "AI-Based Grid Trading Strategy Builder" is conceptualized as a web-based platform, leveraging advanced AI algorithms for optimizing cryptocurrency trading strategies. At its core, the system is structured to facilitate seamless interaction between users and the cryptocurrency market via the Binance API.

##### 2.1.1. Technical Framework

The system operates on a multi-tier architecture:
1. **Front-End Tier:** The user interface, built for web access, is designed for intuitive navigation, allowing users to effortlessly interact with the platform's features.
2. **Application Tier:** This layer handles the core functionalities - strategy creation, optimization using genetic algorithms, and management of user accounts.
3. **Data Tier:** A robust database system stores user information, trading strategies, and historical market data.

#### 2.1.2. Integration with Binance API

A critical component of the system is its integration with Binance's trading API. This allows for real-time market data retrieval, execution of trades, and monitoring of trading activities based on user-defined strategies. The system ensures security in API communication, particularly in handling sensitive data like API keys.

#### 2.1.3. AI-Driven Strategy Optimization

At the heart of the system is the AI module, employing genetic algorithms to analyze historical market data. This module is designed to identify and optimize the most profitable trading strategies, tailored to user preferences and market conditions.

Pseudocode for a genetic algorithm to optimize grid trading strategies:

1. Initialize:
    - Input: candle_chart_data, user_defined_time_period, parameter_ranges
    - Split candle_chart_data into segments of length user_defined_time_period
    - Generate initial population of grid strategies within parameter_ranges

2. Evaluate:
    - For each strategy in population:
        - Calculate performance over each chart segment
        - Average these performances to get strategy's score

3. Evolution Loop:
    - While improvement is observed over last N generations:
        - Select parent strategies based on their scores (consider diversity)
        - Perform crossover and mutation to create new strategies
        - Evaluate new population using step 2

4. Termination:
    - If no improvement over last N generations, exit loop

5. Output:
    - Return the highest scoring strategy from the final population


#### 2.1.4. Scalability and Performance

The design accommodates scalability, capable of handling an increasing number of users and data volume without compromising performance. Cloud-based infrastructure and efficient algorithmic implementations are key considerations to achieve this.

### 2.2 Background to the Project

The "AI-Based Grid Trading Strategy Builder" is conceived in response to the growing interest and demand in sophisticated cryptocurrency trading tools. With the rise of digital currency trading, particularly on platforms like Binance, there has been an increased need for advanced, automated trading strategies that can adapt to the volatile crypto markets. This project aims to cater to experienced traders familiar with grid bots on Binance, offering them a powerful tool to enhance their trading effectiveness.

The core concept is to leverage AI, specifically genetic algorithms, to analyze historical market data and optimize trading strategies. This approach not only promises to improve the profitability of trades but also introduces a level of customization and adaptability previously unavailable in standard trading bots. The project's uniqueness lies in its AI-driven approach to strategy development, a significant advancement over the traditional, manually-set grid trading methods.

By integrating directly with the Binance API, the software ensures seamless execution of trades based on the strategies developed by its AI algorithms. This direct integration is crucial for real-time trading responsiveness, a key factor in the fast-paced crypto trading environment.

The project's inception is grounded in a thorough understanding of the current market needs and technological possibilities, aiming to set a new standard in AI-assisted trading strategies within the cryptocurrency domain.

## 3. System Design
### 3.1. Architectural Design

The architectural design of the "AI-Based Grid Trading Strategy Builder" is a multi-layered structure, strategically organized to ensure robust performance, scalability, and security.
* **Front-End Layer:** This layer includes the user interface components, developed using modern web technologies to provide a responsive and intuitive user experience. It is responsible for presenting information to the user and collecting user inputs.
* **Back-End Layer:** This core layer handles business logic, AI algorithm processing, and interaction with the Binance API. It is developed with a focus on high performance and reliability to manage intensive data processing and real-time trading operations.
* **Database Layer:** A secure and scalable database is used for storing user data, trading strategies, historical market data, and transaction logs. It ensures data integrity and quick access to necessary information.
* **API Layer:** The system integrates with the Binance API for executing trades and retrieving market data. This layer handles API requests and responses, ensuring efficient and secure communication with the cryptocurrency exchange.
* **Security and Compliance:** Throughout all layers, security measures are implemented, including data encryption, secure API key management, and compliance with financial regulations.
* **Cloud Infrastructure:** The system is hosted on a cloud platform, offering scalability and high availability. This infrastructure supports handling high user loads and extensive data processing without compromising performance.

### 3.2. Decomposition Description
#### 3.2.1. System Decomposition

In the AI-Based Grid Trading Strategy Builder project, system decomposition plays a crucial role in breaking down the complex software into smaller, manageable components, enhancing clarity and maintainability. This section will detail each significant component of the system and its function.
1. **User Management Module:** Handles account creation, authentication, and account upgrades. Integrates security measures for user data protection.
2. **Strategy Builder Engine:** The core component where users input parameters to create trading strategies. This engine uses a genetic algorithm to analyze historical market data and optimize strategies for profitability.
3. **Market Data Analyzer:** Responsible for fetching and processing historical market data from Binance and other sources. This data is crucial for the Strategy Builder Engine.
4. **Trading Bot Executor:** Manages the execution of trading strategies on Binance. It communicates with the Binance API, executing trades based on user-defined strategies.
5. **Database Management:** Stores user information, trading strategies, historical data, and transaction logs. Ensures data integrity and efficient retrieval.
6. **User Interface (UI) Layer:** Provides an interactive interface for users to register, create strategies, and manage their accounts.
7. **API Integration Layer:** Facilitates communication between the software and external APIs like Binance for trading operations and data retrieval.
8. **Security Layer:** Ensures secure communication, data encryption, and secure storage of sensitive information like API keys.
9. **Logging and Monitoring:** Tracks system performance, user activities, and potential errors for maintenance and optimization.

#### 3.2.2. Class Diagram
![class-diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/class-diagram.png?raw=true)
### 3.3. System Modeling
#### 3.3.1. Activity Diagrams
##### 3.3.1.1. Register Activity Diagram
![Register Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/activity-diagrams/register-activity-diagram.png?raw=true)
##### 3.3.1.2. Login the System Activity Diagram
![Login the System Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/activity-diagrams/login-activity-diagram.png?raw=true)
##### 3.3.1.3. Account Settings Activity Diagram
![Account Settings Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/activity-diagrams/account-settings-activity-diagram.png?raw=true)
##### 3.3.1.4. Changing Membership Level Activity Diagram
![Changing Membership Level Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/activity-diagrams/changing-membership-level-activity-diagram.png?raw=true)
##### 3.3.1.5. Generating Grid Bot Strategy Activity Diagram
![Generating Grid Bot Strategy Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/activity-diagrams/generating-grid-bot-strategy-activity-diagram.png?raw=true)
##### 3.3.1.6. Importing Ready-Made / Exporting Generated Strategy Activity Diagram
![Importing Ready-Made / Exporting Generated Strategy Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/activity-diagrams/import-export-strategy-activity-diagram.png?raw=true)
##### 3.3.1.7. Simulating Strategy Activity Diagram
![Simulating Strategy Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/activity-diagrams/simulating-strategy-activity-diagram.png?raw=true)
##### 3.3.1.8. Running the Strategy as a Bot Activity Diagram
![Running the Strategy as a Bot Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/activity-diagrams/running-bot-activity-diagram.png?raw=true)
##### 3.3.1.9. Pausing/Ending Running Bot Activity Diagram
![Pausing/Ending Running Bot Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/activity-diagrams/pausing-ending-bot-activity-diagram.png?raw=true)
##### 3.3.1.10. System/User Settings Management Activity Diagram
![System/User Settings Management Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/activity-diagrams/system-user-management-activity-diagram.png?raw=true)
##### 3.3.1.11. Extracting Candle Chart Data Activity Diagram
![Extracting Candle Chart Data Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/activity-diagrams/extracting-chart-data-activity-diagram.png?raw=true)
#### 3.3.2. Sequence Diagrams
##### 3.3.2.1. Register – User Sequence Diagram
![Register – User Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/sequence-diagrams/register-user-sequence-diagram.png?raw=true)
##### 3.3.2.2. Login the System - User Sequence Diagram
![Login the System - User Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/sequence-diagrams/login-the-system-user-sequence-diagram.png?raw=true)
##### 3.3.2.3. Account Settings - User Sequence Diagram
![Account Settings - User Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/sequence-diagrams/account-settings-user-sequence-diagram.png?raw=true)
##### 3.3.2.4. Changing Membership Level - User Sequence Diagram
![Changing Membership Level - User Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/sequence-diagrams/changing-membership-level-user-sequence-diagram.png?raw=true)
##### 3.3.2.5. Generating Grid Bot Strategy - User Sequence Diagram
![Generating Grid Bot Strategy - User Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/sequence-diagrams/generating-grid-bot-strategy-user-sequence-diagram.png?raw=true)
##### 3.3.2.6. Importing Ready-Made Strategies - User Sequence Diagram
![Importing Ready-Made Strategies - User Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/sequence-diagrams/import-strategy-user-sequence-diagram.png?raw=true)
##### 3.3.2.7. Exporting Generated Strategies - User Sequence Diagram
![Exporting Generated Strategies - User Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/sequence-diagrams/export-strategy-user-sequence-diagram.png?raw=true)
##### 3.3.2.8. Simulating Strategy - User Sequence Diagram
![Simulating Strategy - User Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/sequence-diagrams/simulating-strategy-user-sequence-diagram.png?raw=true)
##### 3.3.2.9. Running the Strategy as a Bot - User Sequence Diagram
![Running the Strategy as a Bot - User Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/sequence-diagrams/running-bot-user-sequence-diagram.png?raw=true)
##### 3.3.2.10. Pausing/Ending Running Bots - User Sequence Diagram
![Pausing/Ending Running Bots - User Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/sequence-diagrams/pausing-ending-running-bot-user-sequence-diagram.png?raw=true)
##### 3.3.2.11. System Management - System Administrator Sequence Diagram
![System Management - System Administrator Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/sequence-diagrams/system-management-admin-sequence-diagram.png?raw=true)
##### 3.3.2.12. User Settings Management - System Administrator Sequence Diagram
![User Settings Management - System Administrator Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/sequence-diagrams/user-settings-management-admin-sequence-diagram.png?raw=true)
##### 3.3.2.13. Extracting Candle Chart Data - Time Sequence Diagram
![Extracting Candle Chart Data - Time Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/sequence-diagrams/extracting-chart-data-time-sequence-diagram.png?raw=true)
## 4. User Interface Design
### 4.1 Register Page
![Register Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/interface/register-page.jpg?raw=true)
### 4.2 Login Page
![Login Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/interface/login-page.jpg?raw=true)
### 4.3 Changing Membership Level Page
![Changing Membership Level Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/interface/change-membership-level-page.png?raw=true)
### 4.4 Generating Grid Bot Strategy Page
![Generating Grid Bot Strategy Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/blob/main/documents/sdd/interface/generate-strategy-page.jpg?raw=true)