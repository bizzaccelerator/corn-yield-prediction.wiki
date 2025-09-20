# 📊 Dataset Overview

## 1. Context

- **Source:** This dataset a is free resource uploaded in [kaggle](https://www.kaggle.com/datasets/japondo/corn-farming-data/data) by Joackim Apondo, using csv format. It describes the profiles of corn farmers in Taita Taveta County, Kenya, in East Africa. The data was collected through a survey conducted at the household level, using mobile phones and trained enumerators. The survey data was digitized using software tools such as the Open Data Kit (ODK) and XLSForm.
- **Purpose:** This dataset is used to elaborate a machine learning solution that predict household-level corn yields and support food security decisions for the Mayor’s Office. 
- **Update Frequency:** None.

## 2. Dataset Summary

- Records (rows): 422 rows.
- Features (columns): 22 columns.
- Time Coverage: Unknown.
- Granularity / Unit of Observation: each row represents farmer’s responses to a survey.
- Format & Size: CSV, 65.65 kB.

## 3. Schema (Data Dictionary)

<html>
<body>
<!--StartFragment--><html><head></head><body>
Column Name | Type | Description | Example Value | Notes
-- | -- | -- | -- | --
farmer_id | Integer | Unique identifier for each farmer | 10123 | Primary key
planting_date | Date | Date of planting | 2024-04-15 | YYYY-MM-DD
crop_type | Categorical | Type of crop grown | Corn | Values: Corn, Wheat, Rice
yield_kg | Float | Harvested yield in kilograms | 254.7 | May contain missing values

</body></html><!--EndFragment-->
</body>
</html>



