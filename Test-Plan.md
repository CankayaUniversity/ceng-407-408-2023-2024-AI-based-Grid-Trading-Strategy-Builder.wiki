# 1. INTRODUCTION
## 1.1. VERSION CONTROL

Version No | Description of Changes | Date
-- | -- | --
1.0 | First Version | Apr 15, 2024

## 1.2.	Overview 	
AI Based Grid Trading Strategy Builder Gridy is a project aimed at creating a grid trading strategy. This test plan includes the testing plan of the use cases mentioned in the SRS.

## 1.3.	Scope
This test plan includes the document covering the success or failure cases of the use cases according to the situations.

## 1.4.	Terminology
Acronym | Definition
-- | --
SRS | Software Requirement Specification
SDD | Software Design Description

# 2.	FEATURES TO BE TESTED

This section lists and gives a brief description of all the major features to be tested. For each major feature there will be a Test Design Specification added at the end of this document.
## 2.1.	User Operations (UO)
The testing of user-related operations is crucial for measuring the user-friendliness of the application. User operations include tasks such as user creation, user login, and general user settings (settings adjustable by the user).
## 2.2.	Strategy Operations (SO)
The testing of strategy operations is essential for understanding how well the strategies employed at every stage of trading perform. Strategy operations include tasks such as creating a strategy, importing a strategy, and exporting a strategy.
## 2.3.	Simulation (S)
The testing of the 'simulation' process, which users will heavily rely on, is important to understand the accuracy of the simulations and how well we process the data.
# 3.	Features Not  To Be Tested 
## 3.1.	Hardware Capabilities
Hardware capabilities are a matter for the users and are not within our system's scope; therefore, hardware capabilities will not be tested.
## 3.2.	Data Provider Reliability
The accuracy of historical data provided by the source supplying the data required to generate candle chart data is not within the scope of our system; therefore, the reliability of the data provider will not be tested.
# 4.	Item Pass/Fail Criteria
## 4.1. Exit Criteria
* 100% of the test cases are executed.
* All High and Medium Priority test cases passed.
# 5.	References
[1] Software Requirement Description(SRS), Dec 10, 2023. Available: https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/wiki/Software-Requirement-Specification

[2] Software Design Description(SDD), Jan 3, 2023. Available: https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Grid-Trading-Strategy-Builder/wiki/Software-Design-Description

# 6.	Test Design Specifications
## 6.1 User Operations (UO)
### 6.1.1 Subfeatures to be tested 
#### 6.1.1.1 Login Button (UO.LB)
User can login to the system with right credentials when click “Login Button”.
#### 6.1.1.2 Register Button (UO.RB)
User can create an account when click “Register Button”.
### 6.1.2 Test Cases 
TC ID | Requirements | Priority | Scenario Description
-- | -- | -- | --
UO.LB.01 | - | H | Click “Login Button”, after selecting, enter credentials.
UP.RB.01 | - | H | Click “Register Button”, after selecting,  enter informations.
## 6.2 Strategy Operations (SO)
### 6.2.1 Subfeatures to be tested
#### 6.2.1.1 Generate Strategy Button (SO.GSB)
User can create its own strategy after clicking “Generate Strategy Button”.
#### 6.2.1.2 Import Strategy Button (SO.ISB)
User can import made strategy after clicking “Generate Strategy Button”.
#### 6.2.1.3 Export Strategy Button (SO.ESB)
User can extract its strategy after clicking “Export Strategy Button”.
### 6.2.2 Test Cases

TC ID | Requirements | Priority | Scenario Description
-- | -- | -- | --
SO.GSB.01 | UO.LB.01 | H | Click “Generate Strategy Button”, after selecting, enter the informations.
SO.ISB.01 | UO.LB.01 | L | Click “Import Strategy Button” after selecting, redirect  to import page.
SO.ESB.01 | UO.LB.01SO.GSB.01 | L | Click “Export Strategy Button” after selecting, redirect to export page.

## 6.3 Simulation (S)
### 6.3.1 Subfeatures to be tested
#### 6.3.1.1 Candle Chart Button (S.CCB)
Displays candle chart after clicking “ Candle Chart Button”.
#### 6.3.1.2 Date Button (S.DB)
User can enter the desired date to candle chart after clicking “ Date Button”.
#### 6.3.1.3 Simulate Button (S.SB)
User can simulate a strategy after clicking “ Simulate Button”.
### 6.3.2 Test Cases

TC ID | Requirements | Priority | Scenario Description
-- | -- | -- | --
S.SCCB.01 | UO.LB.01S.DB.01 | H | Click “Candle  Chart Button”, after selecting, display candle chart.
S.DB.01 | UO.LB.01 | H | Click ”Date Button”, after selecting, enter desired date.
S.SB.01 | S.SCCB.01 | H | Click “Simulate Button”, choose strategy, after selecting, run simulation.

# 7. Detailed Test Cases
## 7.1 UO.LB.01

TC_ID | UO.LB.01
-- | --
Purpose | User can enter the system.
Requirements | -
Priority | H
Estimated Time Needed | 10 Seconds.
Dependency | -
Setup | Internet connection must be provided.
Procedure | [A01] Open the system.<br>[A02] Click the button.
Cleanup | Exit the system.

## 7.2 UO.RB.01
TC_ID | UO.RB.01
-- | --
Purpose | User can create an account.
Requirements | -
Priority | H
Estimated Time Needed | 3 Minutes.
Dependency | -
Setup | Internet connection must be provided.
Procedure | [A01] Open the system.<br>[A02] Click the button.
Cleanup | Exit the system.
## 7.3 SO.GSB.01
TC_ID | SO.GSB.01
-- | --
Purpose | User can create new strategies.
Requirements | -
Priority | H
Estimated Time Needed | 10 Minutes.
Dependency | UO.LB.01
Setup | Internet connection must be provided.
Procedure | [A01] Open the system.<br>[A02] Login the sytstem.<br>[A03] Click to generate strategy button.<br>[A04] Enter the required informations.
Cleanup | Go back to previous page.
## 7.4 SO.ISB.01
TC_ID | SO.ISB.01
-- | --
Purpose | User can import strategies.
Requirements | -
Priority | L
Estimated Time Needed | 5 Minutes.
Dependency | UO.LB.01
Setup | Internet connection must be provided.
Procedure | [A01] Open the system.<br>[A02] Login the sytstem.<br>[A03] Click to import strategy button.
Cleanup | Go back to previous page.
## 7.5 SO.ESB.01
TC_ID | SO.ESB.01
-- | --
Purpose | User can export strategies.
Requirements | -
Priority | L
Estimated Time Needed | 2 Minutes.
Dependency | UO.LB.01SO.GSB.01
Setup | Internet connection must be provided.
Procedure | [A01] Open the system.<br>[A02] Login the sytstem.<br>[A03] Click to export strategy button.
Cleanup | Go back to previous page.
## 7.6 S.SCCB.01
TC_ID | S.SCCB.01
-- | --
Purpose | Displays candle chart.
Requirements | Required data must be provided.
Priority | H
Estimated Time Needed | 3 Minutes.
Dependency | UO.LB.01S.DB.01
Setup | Internet connection and data must be provided.
Procedure | [A01] Open the system.<br>[A02] Login the sytstem.<br>[A03] Click to candle chart button.
Cleanup | Go back to previous page.
## 7.7 S.DB.01
TC_ID | S.DB.01
-- | --
Purpose | User can choose desired date.
Requirements | -
Priority | H
Estimated Time Needed | 5 Seconds.
Dependency | UO.LB.01
Setup | Internet connection must be provided.
Procedure | [A01] Open the system.<br>[A02] Login the sytstem.<br>[A03] Click to date button.
Cleanup | Go back to previous page.
## 7.8 S.SB.01
TC_ID | S.SB.01
-- | --
Purpose | User can run a simulation.
Requirements | -
Priority | H
Estimated Time Needed | 10 Minutes.
Dependency | S.SCCB.01
Setup | Internet connection must be provided.
Procedure | [A01] Open the system.<br>[A02] Login the sytstem.<br>[A03] Click to simulation button.<br>[A04] Choose a strategy.<br>[A05] Run simulation.
Cleanup | Go back to previous page.