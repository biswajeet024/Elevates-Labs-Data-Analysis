# Elevates-Labs-Data-Analysis
This dataset contains raw transaction data from a coffee shop . It includes customer names, drinks ordered, prices, payment methods, and other details.

------

## Data Cleaning Process
### 1. **Intial Inspection**
- Loaded the raw dataset in Excel/CSV format.
- Inspected for **missing values**, formatting inconsistencies, and data types.

  ---

  ### 2. **Handling Missing Data**
  - All **missing or blank cells** were **replaced with 'Unknown' ** to maintain structure.
     - This applies to fields like:
     - Customer Name
     - Drink Type
     - Payment Method
     - Size

### 3. **Standardization**
- Ensured consistent capitalization (e.g., "Latte" instead of "latte" or "LATTE")
- Removed any extra leading/trailing whitespaces.

### 4. **Export**
- The cleaned dataset was saved as a new file:
