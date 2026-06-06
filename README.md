# Titanic Data Analysis (EDA) - Task 5

An Exploratory Data Analysis (EDA) on the classic Titanic dataset to identify key factors that influenced passenger survival rates. This project utilizes Python data science libraries to clean, summarize, and visualize data trends.

## 📊 Project Overview
This repository contains the complete deliverables for Task 5 of the data analytics internship. The analysis focuses on understanding passenger demographics (Age, Gender, Socio-economic Class) and their correlation with survival outcomes during the Titanic disaster.

## 📁 Repository Deliverables
* *Titanic_EDA_Task5.ipynb*: The interactive Jupyter Notebook containing all the executed Python code, data summaries, and data visualizations.
* *Titanic_EDA_Task5.pdf*: A frozen, presentation-ready PDF report containing the full visual layout and structural insights for stakeholders.

## 🛠️ Tools & Technologies Used
* *Language:* Python
* *Environment:* VS Code / Jupyter Notebooks
* *Libraries:*
  * pandas & numpy (Data manipulation and structured summaries)
  * matplotlib & seaborn (Statistical data visualization)

---

## 🔍 Key Steps Performed

### 1. Data Inspection & Statistics (.info(), .describe(), .value_counts())
* Checked for missing data values (identified gaps in the Age variable).
* Evaluated central tendencies, noting that the average passenger age was approximately *29.7 years*.
* Discovered a baseline survival imbalance: *549 passengers perished* while *342 survived*.

### 2. Data Visualization
Generated a 4-panel data visualization dashboard to analyze underlying patterns:
* *Age Distribution:* A histogram mapping passenger age ranges.
* *Fare Distribution:* A boxplot identifying significant financial outliers (high-paying luxury ticket holders).
* *Survival by Gender:* A bar plot illustrating discrepancies between male and female survival frequencies.
* *Correlation Heatmap:* A visual matrix detailing linear relationships across numeric variables (e.g., Pclass vs. Fare).

---

## 💡 Final Insights

* *The Gender Factor:* Female passengers had a drastically higher survival rate compared to male passengers, confirming the historical implementation of "women and children first" protocols during evacuation.
* *Socio-Economic Privilege:* A strong negative correlation between Passenger Class (Pclass) and Survival implies that 1st-class status heavily improved a passenger's likelihood of securing a spot on a lifeboat.
* *Ticket Fare Anomalies:* While the vast majority of travelers purchased low-cost tickets (3rd class), the boxplot exposes massive price outliers—representing a small group of high-net-worth individuals purchasing premium luxury accommodations.


