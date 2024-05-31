Welcome to the SQL-Case-Study wiki!

## **Problem Statement**

A bank with branches in the North and Southeast regions, maintains customer data across multiple Excel sheets. These sheets contain demographic details, call records, account information, and transaction histories. The data may have quality issues, and a comprehensive analysis is needed to provide insights at the customer level.

The goal is to create a unified dataset at the customer level, calculate specific metrics, and analyze relationships between various customer attributes. The analysis will also include frequency distributions and statistical relationships to provide actionable insights for the Bank.

## **Approach to Solve the Problem in SQL**

1. **Data Import and Preparation**:
   - Imported data from the Excel file into SQL tables.
   - Cleaned the data by addressing quality issues such as missing values, duplicates, and inconsistent formats.

2. **Data Integration**:
   - Merged data from different tables using customer IDs to create a comprehensive customer-level dataset.
   - Ensured all relevant information from various tables is included in the final dataset.

3. **Feature Engineering**:
   - Calculated customer-level metrics, such as the number of open accounts, number of calls, total balance, and demographic details.
   - Derived additional metrics like average call time, number of transactions, and opening balances for accounts.

4. **Analysis and Export**:
   - Performed bivariate analyses to explore relationships between attributes.
   - Used SQL queries to investigate statistical relationships between variables.
   - Compiled the final dataset and exported it for further analysis or reporting.
