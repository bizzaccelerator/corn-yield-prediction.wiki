# 📊 Dataset Overview: Setting the Foundation for Your MLOps Project

### Why Start with Your Dataset?
Before diving into infrastructure and pipelines, understanding your dataset is crucial for making informed decisions about your MLOps architecture. Your data characteristics will influence everything from storage solutions and compute requirements to model selection and deployment strategies.
### What We'll Cover in This Dataset Overview
This section will help you thoroughly analyze and document your dataset to ensure your MLOps pipeline is built on solid ground. We'll explore:

## 1. Context

- **Source:** This dataset a is free resource uploaded in [kaggle](https://www.kaggle.com/datasets/japondo/corn-farming-data/data) by Joackim Apondo, using csv format. It describes the profiles of corn farmers in Taita Taveta County, Kenya, in East Africa. The data was collected through a survey conducted at the household level, using mobile phones and trained enumerators. The survey data was digitized using software tools such as the Open Data Kit (ODK) and XLSForm.
- **Purpose:** This dataset is used to elaborate a machine learning solution that predict household-level corn yields and support food security decisions for the Mayor’s Office. 
- **Update Frequency:** None.

## 2. Dataset Summary

- Records (rows): 422 rows.
- Features (columns): 22 columns.
- Time Coverage: From 10/24/2022 to 10/28/2022. 
- Granularity / Unit of Observation: each row represents farmer’s responses to a survey.
- Format & Size: CSV, 65.65 kB.

## 3. Schema (Data Dictionary)

The data used is:

|   Column Name |   Type      |              Description          | Example Value | Notes       | 
| ------------- | ----------- | --------------------------------- | ------------- | ----------  | 
| County        | Categorical | One of the 47 administrative units in Kenya and represents the study county | TAITA TAVETA |  | 
| farmer        | Categorical | Anonymized-generated farmer code  | fmr_65        | Primary key | 
| Education     | Categorical | The highest education level attained by a farmer  | Certificate |  | 
| Gender        | Categorical | Farmer gender (binary)            | Male          |             | 
| Age bracket   | Categorical | Farmer age bands                  | 36-45         |             | 
| Household size| Integer     | Number of persons within each sampled household   | 7         |             | 
| Crop          | Categorical | Crop name (corn)                  | corn          |             | 
| Acreage       | Float       | Farm size under corn in acres     | 0.25          |             | 
| Fertilizer amount| Integer  | Average amount of fertilizer used per acre in kilograms     | 50          |             | 
| Laborers      | Integer     | Average number of persons providing labor during the corn farming season     | 3          |             | 
| Yield         | Integer     | Average corn harvested per season in kilograms per acre     | 540        | Target variable            | 
| Power source  | Categorical | Primary power source for the farm     | Manual      |             | 
| Water source  | Categorical | Main water source for corn production | Rain        |             | 
| Main credit source  | Categorical | Anonymized/generated farmer code | Credit groups   |             | 
| Crop insurance  | Boolean        | Whether a farmer insures crop (binary) | No     |             | 
| Farm records  | Boolean        | Whether a farmer keeps corn production records (binary) | Rain        |             | 
| Main advisory source  | Categorical | Primary medium through which farmer receives agro-advisory | Radio  |             | 
| Extension provider| Categorical | Primary agro-advisory and extension provider     | Private Provider         |             | 
| Advisory format  | Categorical | Preferred format for receiving agro-advisory | Phone Calls |             | 
| Advisory language  | Categorical | Preferred language for receiving agro-advisory | Vernacular |             | 
| Latitude | Float       | Farm latitude      | -3.46         |      |
| Longitude| Float       | Farm longitude | 38.35        |       |

## 4. Data Quality Notes

- Missing values: There is no missing data in the dataset.
- Outliers: Please verify extremely high or extreamly low values in corn yield, Fertilizer amount and Acreage. 
- Known issues: None.
- Assumptions: All data was colected through a survey conducted at the household level, using mobile phones and trained enumerators.

## 5. Example Records

Some records in the dataset are the following examples:

```
TAITA TAVETA,fmr_65,Certificate,Male,36-45,7,corn,2,50,2,300,Manual,Rain,Credit groups,No,Yes,Radio,Private Provider,Phone Calls,Vernacular,-3.46,38.35
TAITA TAVETA,fmr_77,Certificate,Male,36-45,7,corn,0.25,50,2,270,Manual,Rain,Credit groups,No,Yes,Radio,County Government,SMS text,Kiswahili,-3.31,38.4
TAITA TAVETA,fmr_89,Certificate,Male,36-45,7,corn,3,251,2,270,Manual,Rain,Credit groups,No,Yes,Radio,Private Provider,Phone Calls,Vernacular,-3.41,38.37
```
