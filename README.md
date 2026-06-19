# Global Superstore Sales & Customer Summary Pipeline

## Project Overview
This project analyzes the Global Superstore dataset. The goal is to transform raw Excel files into a clean dataset and build a **Customer Summary** that helps understand customer behavior and return patterns over time.

---

## Project Goals
- Merge Orders and Returns datasets to identify returned transactions.
- Clean and standardize messy column names.
- Convert raw transactions into customer-level insights.
- Track high-value customers and return behavior.

---

## Data Cleaning & Processing

### Column Standardization
The dataset contained inconsistent column naming such as extra spaces, mixed capitalization, and special characters. These were standardized into a consistent format to make the data easier to work with.

---

### Merging Orders and Returns
The Orders and Returns datasets were combined using a shared identifier to determine which transactions were returned. Missing return information was treated as non-returned transactions to keep the dataset consistent.

---

### Feature Engineering
Date fields were converted into proper datetime formats to allow accurate time-based analysis. A shipping duration metric was created to measure the time difference between order placement and shipment delivery.

---

## Customer Summary Table

The main focus of this project is shifting from individual transactions to a customer-level view.

The dataset was grouped by customer to build a summary containing:

- Total number of orders per customer  
- Total spending over time  
- First purchase information (date, order reference, shipping method)  
- Most recent purchase information  
- Return behavior indicator showing whether the customer has ever returned an item  

This transformation allows deeper understanding of customer value and behavior patterns instead of analyzing isolated orders.

---

## How to Use This Project

1. Place the Global Superstore dataset file in the project directory  
2. Run the provided analysis script or notebook  
3. The process will clean the data and generate a structured customer summary output  

---

## Notes
This project is designed to convert raw transactional data into meaningful business insights that can support customer analysis and decision-making.