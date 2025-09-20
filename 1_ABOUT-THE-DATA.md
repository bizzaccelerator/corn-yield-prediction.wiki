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


|   Column Name |   Type      |              Description          | Example Value | Notes       | 
| ------------- | ----------- | --------------------------------- | ------------- | ----------  | 
| County        | Text        | One of the 47 administrative units in Kenya and represents the study county | TAITA TAVETA |  | 
| farmer        | Text        | Anonymized-generated farmer code  | fmr_65        | Primary key | 
| Education     | Text        | The highest education level attained by a farmer  | Certificate |  | 
| Gender        | Text        | Farmer gender (binary)            | Male          |             | 
| Age bracket   | Text        | Farmer age bands                  | 36-45         |             | 
| Household size| Integer     | Number of persons within each sampled household   | 7         |             | 
| Crop          | Text        | Crop name (corn)                  | corn          |             | 
| Acreage       | Float       | Farm size under corn in acres     | 0.25          |             | 
| Fertilizer amount| Integer  | Average amount of fertilizer used per acre in kilograms     | 50          |             | 
| Laborers      | Integer     | Average number of persons providing labor during the corn farming season     | 3          |             | 
| Yield         | Integer     | Average corn harvested per season in kilograms per acre     | 540        | Target variable            | 
| Power source  | Text        | Primary power source for the farm     | Manual      |             | 
| Water source  | Text        | Main water source for corn production | Rain        |             | 
| Main credit source  | Text        | Anonymized/generated farmer code | Credit groups   |             | 
| Crop insurance  | Boolean        | Whether a farmer insures crop (binary) | No     |             | 
| Farm records  | Boolean        | Whether a farmer keeps corn production records (binary) | Rain        |             | 




| planting_date | Date        | Date of planting                  | 2024-04-15    | YYYY-MM-DD  | 
| crop_type     | Categorical | Type of crop grown                | Corn          | Values: Corn, Wheat, Rice |
| yield_kg      | Float       | Harvested yield in kilograms      | 254.7         | May contain missing values |





Farm records: Whether a farmer keeps corn production records (binary)
Main advisory source: Primary medium through which farmer receives agro-advisory
Extension provider: Primary agro-advisory and extension provider
Advisory format: Preferred format for receiving agro-advisory
Advisory language: Preferred language for receiving agro-advisory
Latitude: Farm latitude
Longitude: Farm longitude

