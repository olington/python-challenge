# Mars Exploration: Web Scraping and Weather Data Analysis

## Project Overview

This project explores publicly available Mars news and weather data using Python, automated web browsing, web scraping, data analysis and visualisation techniques.

The project demonstrates how unstructured and semi-structured web data can be extracted, transformed into structured datasets and analysed to uncover meaningful insights.

The project is divided into two parts:

- **Mars News Scraping:** Extracting news article titles and summaries through automated web browsing and web scraping.
- **Mars Weather Data Analysis:** Extracting and analysing temperature and atmospheric pressure measurements collected by NASA's Curiosity rover to understand weather patterns on Mars.

## Project Objectives

- Automate web data collection using Python.
- Extract structured and unstructured data from HTML web pages.
- Transform raw web data into structured datasets.
- Perform data cleaning and data type conversion.
- Conduct exploratory data analysis (EDA).
- Identify seasonal temperature and atmospheric pressure patterns on Mars.
- Communicate analytical findings through data visualisations.
- Export processed datasets for further analysis and reporting.

## Technologies and Tools

- Python
- Pandas
- Beautiful Soup
- Splinter
- Matplotlib
- Jupyter Notebook
- HTML
- CSV
- Git and GitHub

## Part 1: Mars News — Web Scraping

### Project Description

This section focuses on developing an automated web scraping process to collect news article titles and preview text from a Mars news website.

The extracted information is organised into structured Python data formats, making it easier to access, process and analyse.

### Data Extraction Process

- Used Splinter to automate web browsing and access the Mars news website.
- Inspected the HTML page structure to identify relevant elements.
- Used Beautiful Soup to parse HTML content.
- Extracted news article titles and their corresponding preview text.
- Stored each article as a Python dictionary containing two keys: `title` and `preview`.
- Combined the dictionaries into a Python list to create a structured collection of news articles.
- Displayed the extracted information in Jupyter Notebook.

### Skills Demonstrated

- Automated web browsing
- HTML inspection and parsing
- Web scraping
- Text extraction
- Python lists and dictionaries
- Transformation of unstructured data into structured data
- Automated data collection

## Part 2: Mars Weather — Data Analysis

### Project Description

This section explores historical weather measurements collected by NASA's Curiosity rover on Mars.

Using web scraping, data transformation and exploratory data analysis, the project investigates variations in temperature, atmospheric pressure and Martian seasonal patterns.

### Data Source

The weather dataset was extracted from the following publicly available website:

[Mars Temperature Data](https://static.bc-edx.com/data/web/mars_facts/temperature.html)

### Dataset Description

The dataset contains seven variables:

| Variable | Description |
|---|---|
| `id` | Unique identification number of a transmission from the Curiosity rover |
| `terrestrial_date` | Earth date on which the measurement was recorded |
| `sol` | Number of elapsed Martian days since Curiosity landed on Mars |
| `ls` | Solar longitude |
| `month` | Martian month |
| `min_temp` | Minimum daily temperature in degrees Celsius |
| `pressure` | Atmospheric pressure at Curiosity's location |

### Data Extraction and Preparation

The following steps were performed to prepare the dataset for analysis:

- Automated navigation to the Mars weather data website using Splinter.
- Inspected the HTML structure to identify the relevant weather table.
- Extracted tabular data using Beautiful Soup.
- Converted the extracted data into a structured Pandas DataFrame.
- Assigned appropriate column names.
- Examined the data types of each variable.
- Converted variables into appropriate datetime, integer and floating-point data types.
- Exported the processed dataset to a CSV file.

### Exploratory Data Analysis

The analysis was conducted to answer the following questions:

1. How many months exist in a Martian year?
2. How many Martian days of weather observations are available in the dataset?
3. Which Martian months have the lowest and highest average minimum temperatures?
4. Which Martian months have the lowest and highest average atmospheric pressure?
5. Approximately how many Earth days make up a Martian year?

### Data Visualisation

Matplotlib was used to create visualisations that communicate weather patterns and support the interpretation of analytical findings.

#### Average Minimum Temperature by Martian Month

A bar chart was created to compare average minimum daily temperatures across Martian months and identify the coldest and warmest periods at Curiosity's location.

#### Average Atmospheric Pressure by Martian Month

A bar chart was developed to compare atmospheric pressure across Martian months and identify periods of high and low atmospheric pressure.

#### Minimum Temperature Over Time

A time-series visualisation was created to investigate recurring temperature patterns and estimate the approximate duration of a Martian year in Earth days.

## Data Export and Reporting

The processed Mars weather dataset was exported to a CSV file, allowing the data to be reused in other analytical tools, visualisation platforms and future research projects.

The Jupyter Notebooks provide a documented and reproducible workflow covering data extraction, preparation, analysis and visualisation.

## Technical Skills Demonstrated

- Web scraping and automated data collection
- Data extraction and transformation
- Data cleaning and preparation
- Data type conversion
- Exploratory data analysis
- Data aggregation and statistical calculations
- Time-series analysis
- Data visualisation and interpretation
- Data export and reporting
- Reproducible analytical workflows

## Future Improvements

- Automate periodic collection of Mars news articles.
- Perform natural language processing and sentiment analysis on extracted news articles.
- Investigate correlations between atmospheric pressure and temperature.
- Develop an interactive Mars weather dashboard using Power BI or Plotly.
- Explore seasonal forecasting using time-series analysis.
- Store extracted data in a relational database using SQL.

## Conclusion

This project demonstrates the application of Python in collecting, processing and analysing real-world web data.

By combining automated web scraping, data transformation, exploratory data analysis and visualisation, the project showcases an end-to-end analytical workflow that transforms raw web content into structured datasets and meaningful insights about Martian weather conditions.

## Author

**Ola Olupeka — Data Analyst**

Interests: Data Analytics, Business Intelligence, Web Scraping, Data Visualisation, Python, SQL and Data Science.
