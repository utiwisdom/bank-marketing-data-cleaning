# Bank Marketing Data Cleaning

Cleaning and restructuring a bank's marketing campaign data into three database-ready tables, using Python and pandas.

## Business Problem

A bank ran a marketing campaign to get customers to take out personal loans. It plans to run more campaigns and wants to store all of them in a **PostgreSQL database**. For that to work, the data has to follow a strict structure and consistent data types, so that this campaign, and every future one, can be imported without rework.

The raw file, `bank_marketing.csv`, mixes client details, campaign activity and economic indicators in one wide table with inconsistent formatting. My task was to clean it and split it into three normalised tables linked by `client_id`.

## What I Did

- Split 41,188 raw records into three tables: `client`, `campaign` and `economics`
- Standardised text values, replacing `.` with `_` in `job` and `education`
- Converted `"unknown"` education values to proper missing values (`NaN`) so they load as `NULL` in PostgreSQL
- Converted the yes/no/success style columns into true boolean fields
- Built a proper `last_contact_date` datetime column from separate `day` and `month` columns plus a new `year` column (2022)
- Exported three CSVs with no index, ready for import

## Output Tables

### `client.csv`

| Column | Type | Cleaning applied |
|---|---|---|
| client_id | integer | None |
| age | integer | None |
| job | object | `.` replaced with `_` |
| marital | object | None |
| education | object | `.` replaced with `_`, `"unknown"` set to NaN |
| credit_default | bool | `True` if "yes", otherwise `False` |
| mortgage | bool | `True` if "yes", otherwise `False` |

### `campaign.csv`

| Column | Type | Cleaning applied |
|---|---|---|
| client_id | integer | None |
| number_contacts | integer | None |
| contact_duration | integer | None |
| previous_campaign_contacts | integer | None |
| previous_outcome | bool | `True` if "success", otherwise `False` |
| campaign_outcome | bool | `True` if "yes", otherwise `False` |
| last_contact_date | datetime | Built from `day`, `month` and `year` (2022), format `YYYY-MM-DD` |

### `economics.csv`

| Column | Type | Cleaning applied |
|---|---|---|
| client_id | integer | None |
| cons_price_idx | float | None |
| euribor_three_months | float | None |

## Sanity Checks

The boolean conversions were checked against the raw value counts:

| Column | Raw value | Count in raw data |
|---|---|---|
| credit_default | yes | 3 |
| mortgage | yes | 21,576 |
| previous_outcome | success | 1,373 |
| campaign_outcome | yes | 4,640 |

Only these values become `True`. `"unknown"` and `"no"` both become `False`, as the brief specifies.

## Why This Matters

- **Consistent schema:** fixed data types mean future campaigns can be imported into the same PostgreSQL tables.
- **Normalised design:** client, campaign and economic data are stored separately and linked by `client_id`, which avoids repeating data.
- **Analysis-ready:** boolean outcomes and a real date column make it straightforward to measure conversion rate and campaign timing.

## Tools Used

- Python 3
- pandas
- NumPy
- Jupyter Notebook (VS Code)

## How to Run

~~~bash
git clone https://github.com/utiwisdom/bank-marketing-data-cleaning.git
cd bank-marketing-data-cleaning

python -m venv venv
source venv/Scripts/activate     # Windows (Git Bash)
# source venv/bin/activate       # Mac/Linux

pip install pandas numpy ipykernel
~~~

Open `notebook.ipynb`, select the `venv` kernel and click **Run All**. The three CSV files are regenerated in the project folder.

## Project Structure

~~~
bank-marketing-data-cleaning/
├── notebook.ipynb
├── bank_marketing.csv      # raw input
├── client.csv              # output
├── campaign.csv            # output
├── economics.csv           # output
├── piggy_bank.jpg
└── README.md
~~~

## Possible Next Steps

- Write the PostgreSQL `CREATE TABLE` statements with primary and foreign keys on `client_id`
- Load the three tables into a PostgreSQL database
- Analyse conversion rate by job, education and contact month

## Author

**Wisdom Uti**
ALX Data Engineering Graduate | Data Science Volunteer Mentor
[LinkedIn](https://linkedin.com/in/uti-wisdom-286602228/) · [GitHub](https://github.com/utiwisdom)
