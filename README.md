# Flight Data Cleaning & Feature Engineering

## Project Overview
This project demonstrates the process of **cleaning and preprocessing a flight dataset** to make it **ML-ready**. The dataset contains information about flights such as airline, source, destination, departure/arrival times, duration, total stops, additional info, and price.  

The goal of this project is to transform raw flight data into a structured and clean dataset that can be used for analysis or future machine learning projects.  

---

## Dataset Description
The dataset contains the following columns:

- **Airline**: Name of the airline (categorical)  
- **Date_of_Journey**: Date of the journey  
- **Source**: Departure city  
- **Destination**: Arrival city  
- **Dep_Time**: Departure time  
- **Arrival_Time**: Arrival time  
- **Duration**: Total duration of the flight  
- **Total_Stops**: Number of stops  
- **Additional_Info**: Extra information about the flight  
- **Price**: Ticket price (target variable for ML, if used)  

After feature engineering, additional columns were created:

- **Journey_Day**, **Journey_Month**: Extracted from `Date_of_Journey`  
- **Dep_Hour**, **Dep_Minute**, **Arrival_Hour**, **Arrival_Minute**: Extracted from departure and arrival times  
- **Duration_mins**: Duration converted to total minutes  

---

## Key Steps in Data Cleaning & Feature Engineering

1. **Missing Values Handling**:  
   - Checked for missing data and imputed or removed missing values where necessary.  

2. **Duplicates Removal**:  
   - Removed duplicate rows to ensure dataset consistency.  

3. **Data Type Conversion**:  
   - Converted date/time columns to proper datetime format.  
   - Converted categorical columns to `category` type.  

4. **Feature Engineering**:  
   - Extracted day and month from `Date_of_Journey`.  
   - Extracted hours and minutes from `Dep_Time` and `Arrival_Time`.  
   - Converted `Duration` from string format to total minutes.  

5. **Dropping Irrelevant Columns**:  
   - Dropped `Route` and original columns which were transformed into numeric features.  

6. **Categorical Encoding**:  
   - Applied **One-Hot Encoding** to `Airline`, `Source`, `Destination`, and `Total_Stops`.  
   - Applied **Label Encoding** to `Additional_Info`.  

7. **Outlier Detection**:  
   - Checked for outliers in numerical columns (`Price`, `Duration_mins`) and confirmed no major outliers present.  

---

## Tools & Libraries
- Python  
- Pandas  
- NumPy  
- Matplotlib & Seaborn (for visualization)  
- scikit-learn (for encoding & preprocessing)  

---

## Result
The final dataset is **cleaned, structured, and ML-ready**, with:  

- All categorical variables encoded  
- Features engineered for better analysis  
- Irrelevant or redundant columns removed  
- Dataset free of duplicates and missing values  

This project demonstrates a complete **data preprocessing workflow** which is essential for any data analysis or machine learning pipeline.

