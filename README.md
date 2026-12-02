# Bike Sharing Data Analysis & Dashboard

An end-to-end data analysis project using the **Bike Sharing Dataset** to explore daily bike rental patterns in Washington, D.C., from 2011 to 2012. This project focuses on identifying seasonal rental growth, understanding the relationship between weather conditions and bike rentals, and presenting the findings through an interactive Streamlit dashboard.

## Project Overview

The project covers the data analysis process, starting from data wrangling and exploratory data analysis (EDA) to data visualization and drawing actionable conclusions.

The analysis uses `day.csv`, which contains **731 records and 16 columns** of daily bike rental information from January 2011 to December 2012.

### Business Questions

This project addresses the following business questions:

1. **Seasonal Rental Growth**

   Which season recorded the highest percentage growth in average daily bike rentals in Washington, D.C., based on a comparison between 2011 and 2012?

2. **Weather-Based Rental Patterns**

   How did the average number of daily bike rentals vary across different weather conditions in Washington, D.C., from January 2011 to December 2012?

## Key Findings

Based on the analysis, several key findings were identified:

- **Highest Seasonal Growth:** Spring recorded the highest growth in average daily bike rentals, increasing by **111.29%** in 2012 compared to 2011.
- **Weather and Bike Rentals:** Clear weather recorded the highest average daily rentals at **4,846.62**, followed by misty or cloudy conditions at **4,022.01**.
- **Lowest Average Rentals:** Light rain or snow conditions recorded the lowest average daily rentals at **1,803.29**.

These findings can help bike-sharing operators anticipate seasonal demand and adjust bike availability based on weather conditions.

## Analysis Process

The project consists of the following stages:

1. **Data Wrangling**
   - Gathering the daily bike-sharing dataset.
   - Assessing data quality, including data types, missing values, duplicates, consistency, and potential outliers.
   - Cleaning the data by correcting data types and handling identified outliers.

2. **Exploratory Data Analysis (EDA)**
   - Analyzing rental distributions and summary statistics.
   - Exploring seasonal rental patterns.
   - Examining rental patterns across different weather conditions.
   - Investigating relationships between numerical variables.

3. **Data Visualization**
   - Comparing average daily rentals and seasonal growth.
   - Visualizing rental patterns based on weather conditions.

4. **Advanced Analysis**
   - Applying **Binning** to categorize daily rental demand into Low, Medium, and High levels.
   - Examining demand distribution across seasons and weather conditions.

5. **Conclusion & Recommendation**
   - Summarizing the main findings.
   - Providing recommendations for seasonal planning and weather-based operational adjustments.

## Dashboard Features

The interactive dashboard is built using Streamlit and provides the following features:

- **Date Range Filter:** Filter the analysis based on a selected date range.
- **Rental Summary:** Display total rentals, registered-user rentals, and casual-user rentals.
- **User Composition:** Visualize the proportion of rentals from registered and casual users.
- **Seasonal Rental Growth:** Compare the percentage growth in average daily rentals across seasons between 2011 and 2012.
- **Weather-Based Analysis:** Compare average daily rentals across different weather conditions.
- **Seasonal Comparison:** Compare average daily rentals across seasons for 2011 and 2012.

## Technologies & Libraries

The project uses the following tools and Python libraries:

- **Python 3.11**
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical operations.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical data visualization.
- **Streamlit** – Interactive dashboard development.

## Project Structure

```text
Bike-Sharing-Data-Analysis/
│
├── dashboard/
│   ├── dashboard.py
│   └── main_data.csv
│
├── day.csv
├── notebook.ipynb
├── requirements.txt
└── README.md
```

## Installation & Setup

Make sure Python 3.11 and Git are installed on your system.

### 1. Clone the Repository

```bash
git clone https://github.com/brrraar/Submission-Fundamental-Analisis-Bike-Sharing.git
cd Submission-Fundamental-Analisis-Bike-Sharing
```

### 2. Set Up the Environment

Choose one of the following methods.

**Option A: Using Anaconda**

```bash
conda create --name bike-sharing python=3.11
conda activate bike-sharing
pip install -r requirements.txt
```

**Option B: Using Pipenv**

```bash
pip install pipenv
pipenv --python 3.11
pipenv shell
pip install -r requirements.txt
```

### 3. Run the Streamlit Dashboard

```bash
cd dashboard
streamlit run dashboard.py
```

## Dataset

The analysis uses the **Bike Sharing Dataset**, specifically the daily rental data stored in `day.csv`.

The dataset contains information about:

- Date and seasonal information.
- Weather conditions.
- Temperature, humidity, and wind speed.
- Casual and registered user rentals.
- Total daily bike rentals.

## Author

**Abrar Rahman Haqeem Bachrie**

- GitHub: [@brrraar](https://github.com/brrraar)
