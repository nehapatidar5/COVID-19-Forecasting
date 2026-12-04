# COVID-19 Data Analysis and Forecasting

### Project Overview

This project focuses on analyzing historical COVID-19 data and forecasting future confirmed cases using Python and Facebook Prophet.

It explores COVID-19 trends across different countries, with a detailed comparison of the US, Brazil, and Russia. The project also applies time series forecasting to predict confirmed COVID-19 cases for the next 7 days.

### Objectives

- Analyze historical COVID-19 data.
- Perform data cleaning and preprocessing.
- Explore confirmed, death, recovered, and active cases.
- Identify the most affected countries.
- Compare COVID-19 trends across the US, Brazil, and Russia.
- Forecast future confirmed cases using Facebook Prophet.
- Evaluate forecasting performance using cross-validation and performance metrics.

### Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Facebook Prophet
- Jupyter Notebook

### Dataset Information

The project uses a historical COVID-19 dataset containing information about confirmed cases, deaths, recovered cases, active cases, countries, and dates.
The dataset is used to analyze the spread of COVID-19 and identify trends across different countries.

Dataset Source: https://drive.google.com/file/d/1stLh4iwPS_szCE_bkt4w2Vy6UCybKO0q/view

### Project Workflow

1. Data Loading and Preprocessing

- Imported the required Python libraries.
- Loaded the COVID-19 dataset.
- Inspected and renamed columns.
- Converted date columns into datetime format.
- Prepared the data for further analysis.

2. Exploratory Data Analysis (EDA)

- Aggregated confirmed cases date-wise and country-wise.
- Identified the top three countries based on confirmed cases: the US, Brazil, and Russia.
- Analyzed and compared daily confirmed cases, deaths, and recovered cases.
- Created visualizations to understand COVID-19 trends.

3. Data Visualization

- Created line plots to compare confirmed cases, deaths, and recovered cases across the three countries.
- Used Plotly to create an interactive world map showing COVID-19 statistics across countries.

4. Time Series Forecasting Using Prophet

- Prepared the data for the Prophet model.
- Renamed the date and confirmed cases columns to "ds" and "y".
- Trained the Prophet forecasting model.
- Generated predictions for the next 7 days.
- Visualized the forecast results.

5. Model Evaluation

- Applied cross-validation to evaluate the forecasting model.
- Used performance metrics to assess prediction accuracy.
- Visualized forecasting performance using MAPE.

### Key Findings

- The US recorded the highest confirmed cases and deaths among the three selected countries.
- Brazil recorded the highest recovered cases among the three countries.
- Russia showed comparatively lower numbers across the analyzed categories.
- The Prophet model was used to forecast confirmed COVID-19 cases for the next 7 days.

### Model Performance

The forecasting model was evaluated using cross-validation.

- RMSE: 1,765,225
- MAPE: 11.69%

### Conclusion

This project demonstrates how Python, data analysis, visualization, and time series forecasting can be used to analyze real-world COVID-19 data.

The analysis helped identify country-wise trends and compare confirmed cases, deaths, and recoveries across the US, Brazil, and Russia. Finally, the Prophet model was applied to forecast future confirmed COVID-19 cases and evaluate its performance using cross-validation.


### How to Run the Project

1. Clone the repository.
2. Install the required libraries.
3. Open the Jupyter Notebook.
4. Run the notebook cells to perform the analysis and forecasting.

### Author

Neha Patidar
