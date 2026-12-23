# Financial and Electoral Data Analysis with Python

## Project Overview

This project demonstrates the application of Python in analysing financial records and electoral data to extract meaningful insights and automate reporting processes.

The project consists of two independent analyses:

- **PyBank:** Financial performance analysis using historical profit and loss records.
- **PyPoll:** Electoral data analysis to determine voter distribution, candidate performance and election outcomes.

Both analyses demonstrate how raw CSV data can be transformed into structured reports that support informed decision-making.

## Project Objectives

- Extract and process data from CSV files.
- Calculate key performance indicators (KPIs).
- Identify trends and significant changes in financial performance.
- Analyse voter distribution and candidate performance.
- Automate the generation of analytical reports.
- Present findings in a clear and understandable format.

## Technologies and Technical Skills

- Python
- CSV file processing
- Data manipulation
- Exploratory data analysis
- Statistical calculations
- Python lists and dictionaries
- Conditional statements and loops
- File handling
- Automated reporting
- Git and GitHub

## Project 1: PyBank — Financial Performance Analysis

### Business Problem

Understanding financial performance over time is important for identifying changes in profitability, monitoring business performance and supporting financial planning.

This analysis examines historical financial records to evaluate overall profitability, monthly financial changes and periods of significant financial gain or decline.

### Dataset Description

The `budget_data.csv` dataset contains 86 monthly financial records with the following variables:

| Variable | Description |
|---|---|
| Date | Month and year of the financial record |
| Profit/Losses | Financial profit or loss recorded for each month |

### Analytical Approach

The analysis involved:

1. Importing and processing financial records from a CSV file.
2. Calculating the total number of months.
3. Calculating cumulative profits and losses.
4. Computing month-to-month changes in financial performance.
5. Calculating the average monthly change.
6. Identifying the greatest increase and decrease in profits.
7. Generating an automated financial summary report.

### Analysis Results

| Financial Metric | Result |
|---|---:|
| Total Months | 86 |
| Net Profit/Loss | $22,564,198 |
| Average Monthly Change | -$8,311.11 |
| Greatest Increase in Profits | $1,862,002 |
| Date of Greatest Increase | August 2016 |
| Greatest Decrease in Profits | -$1,825,558 |
| Date of Greatest Decrease | February 2014 |

### Key Financial Insights

- The business recorded a positive net financial result of approximately $22.56 million over the 86-month period.
- Despite the positive cumulative result, the average month-to-month change was negative, indicating that the final monthly financial result was lower than the initial monthly result.
- August 2016 recorded the greatest monthly increase in profits, at approximately $1.86 million.
- February 2014 recorded the greatest monthly decrease in profits, at approximately $1.83 million.
- The large monthly changes highlight the importance of monitoring financial performance and investigating periods of significant fluctuation.

## Project 2: PyPoll — Electoral Data Analysis

### Business Problem

Manual vote counting can be time-consuming and prone to human error, particularly when processing large volumes of electoral records.

This project applies Python to automate vote counting, calculate candidate performance and determine an election winner based on the popular vote.

### Dataset Description

The `election_data.csv` dataset contains 369,711 voting records with three variables:

| Variable | Description |
|---|---|
| Voter ID | Voter identification number |
| County | County associated with the voting record |
| Candidate | Candidate who received the vote |

### Analytical Approach

The analysis involved:

1. Importing electoral records from a CSV file.
2. Calculating the total number of votes cast.
3. Identifying candidates who received votes.
4. Aggregating votes by candidate.
5. Calculating each candidate's percentage of the total votes.
6. Determining the election winner.
7. Generating an automated election results report.

### Election Results

| Candidate | Total Votes | Vote Percentage |
|---|---:|---:|
| Charles Casper Stockham | 85,213 | 23.049% |
| Diana DeGette | 272,892 | 73.812% |
| Raymon Anthony Doane | 11,606 | 3.139% |
| **Total** | **369,711** | **100%** |

**Election Winner: Diana DeGette**

### Key Electoral Insights

- A total of 369,711 votes were processed across three candidates.
- Diana DeGette received approximately 74% of all votes cast.
- The winning candidate received 187,679 more votes than the second-placed candidate.
- Python enabled the automated aggregation and analysis of hundreds of thousands of voting records without manual counting.

## Reporting Automation

Both Python scripts are designed to:

- Read and process raw CSV files.
- Perform calculations automatically.
- Display analytical results in the terminal.
- Export results to text files for documentation and reporting.

This approach improves reporting efficiency, consistency and reproducibility while reducing manual calculations.

## Future Improvements

- Implement data cleaning and validation checks.
- Use Pandas for more advanced data manipulation.
- Visualise monthly financial performance and profitability trends.
- Analyse voter distribution across counties.
- Develop interactive dashboards using Power BI or Python.
- Implement exception handling and automated testing.

## Conclusion

This project demonstrates my ability to process raw datasets, perform analytical calculations, identify meaningful insights and automate reporting using Python.

It highlights the practical application of programming and data analytics in solving real-world business and organisational problems.

## Author

**Ola Olupeka — Data Analyst**

Interests: Data Analytics, Business Intelligence, Data Visualisation, Python, SQL and Reporting Automation.
