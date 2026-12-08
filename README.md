# AtmoSync

## Micro-Climate Arbitrage Analytics

**Project category:** Data Analytics Internship Project

AtmoSync is a data analytics project that brings together container
sensor telemetry, commodity information, market prices, and
transportation-route data. The project focuses on data collection
review, data quality validation, SQL-based analysis, and transparent
reporting to support supply-chain and micro-climate analytics.

> **Data-use note:** Sensor readings in the current dataset are
> simulated. Commodity records contain example or placeholder
> information. Missing market-price and route values are intentionally
> retained as `NULL` until verified source data is available.

------------------------------------------------------------------------

## 1. Project objectives

-   Review the structure, completeness, and consistency of the supplied
    datasets.
-   Validate sensor readings and their 15-minute timestamp sequence.
-   Identify missing values, duplicates, invalid ranges, and potential
    statistical outliers.
-   Build a MySQL script for table creation, data loading, validation,
    and analytical queries.
-   Analyse sensor behaviour, market-price observations, and
    transportation-route information.
-   Document findings, limitations, and outstanding data requirements
    without fabricating values.

## 2. Dataset overview

  ------------------------------------------------------------------------
  Dataset                                    Records Current observations
  --------------------- ---------------------------- ---------------------
  `Sensor_Data`                                1,000 Five containers
                                                     (`C001`--`C005`), 200
                                                     readings per
                                                     container

  `Commodity_Data`                                 3 Example project
                                                     records; some variety
                                                     details are
                                                     placeholders

  `Market_Prices`                                  9 Eight records have
                                                     missing minimum,
                                                     modal, and maximum
                                                     prices

  `Transport_Routes`                               3 Distance and
                                                     estimated transport
                                                     cost are missing for
                                                     all three routes

  `Data_Sources`                                   6 Two source URL values
                                                     are missing
  ------------------------------------------------------------------------

The four SQL data tables contain 1,015 records in total. `Data_Sources`
is also documented in the workbook and validation reports.

## 3. Data validation findings

### Sensor telemetry

-   Timestamp coverage: 1 November 2026 to 3 November 2026.
-   All 995 consecutive within-container intervals checked are exactly
    15 minutes.
-   Temperature range: 3.96--10.78 °C.
-   Relative humidity range: 59.9--81.8%.
-   Vibration range: 0.02--0.64 g.
-   IQR screening identified six potential vibration outliers. These are
    review flags, not confirmed errors, and were not changed.

### Other datasets

-   `Commodity_Data`: three records, with example or unrecorded variety
    details.
-   `Market_Prices`: 24 missing cells across the minimum, modal, and
    maximum price columns (eight missing values in each column).
-   `Transport_Routes`: all three records have missing road distance and
    estimated transport cost.
-   `Data_Sources`: two source URL cells are blank for simulated/example
    datasets.

Missing values and potential outliers are preserved. No source records
were deleted and no missing values were invented or imputed.

## 4. SQL analytics and validation

The main SQL script, `AtmoSyncl_MySQL.sql`, contains database/table
setup, inserts, data-quality checks, and analysis queries.

The current analysis coverage includes:

-   **Sensor checks:** missing values, duplicates, timestamp continuity,
    container IDs, and physical-range screening.
-   **Temperature analytics:** sudden temperature-change detection,
    container stability, and temperature risk assessment.
-   **Humidity analytics:** container profiles, daily trends,
    consecutive-reading changes, variability, and potential outlier
    screening.
-   **Vibration analytics:** container profiles, consecutive-reading
    changes, variability ranking, hourly trends, and combined sensor
    monitoring.
-   **Market-price analytics:** consecutive-date price movement,
    percentage change, market summaries, price spread, completeness, and
    market ranking.
-   **Route analytics:** route completeness, cost-per-kilometre where
    inputs exist, route metric availability, and missing-data
    requirements.
-   **Data-quality analytics:** timestamp coverage, irregular intervals,
    sensor completeness, provenance/status distribution, and daily
    reading counts.

Analytical outputs depend on the values present in the source data. For
example, cost-per-kilometre analysis cannot return a calculated value
for routes whose distance or cost is missing.

## 5. Project workflow

1.  Review the source workbook and its datasets.
2.  Inspect completeness, duplicates, timestamp continuity, value
    ranges, and potential outliers.
3.  Preserve source values and document unresolved data issues.
4.  Use the SQL script to define tables and load the project records.
5.  Run validation and analytical queries in MySQL.
6.  Compare actual SQL outputs with the independently inspected expected
    results.
7.  Record execution evidence and update the validation reports after
    verification.

## 6. Repository files

  -------------------------------------------------------------------------------------
  File                                              Purpose
  ------------------------------------------------- -----------------------------------
  `AtmoSyncl_MySQL.sql`                             MySQL database setup, table
                                                    definitions, inserts, validation,
                                                    and analytics

  `AtmoSync_Final_Validated.xlsx`                   Validated workbook with summary and
                                                    screening sheets

  `AtmoSync_Data_Cleaning_Validation_Report.docx`   Detailed data cleaning and
                                                    validation report

  `AtmoSync_Excel_Validation_Report.txt`            Excel dataset validation findings

  `AtmoSync_SQL_Validation_Report.txt`              SQL validation coverage, expected
                                                    results, and execution status

  `AtmoSync_Data_Dictionary.md`                     Dataset and field definitions, if
                                                    included in the repository
  -------------------------------------------------------------------------------------

## 7. Technologies used

-   SQL and MySQL
-   Microsoft Excel
-   Data cleaning and validation
-   Exploratory data analysis
-   Window functions and aggregate queries

## 8. Execution instructions and safety note

1.  Open `AtmoSyncl_MySQL.sql` in MySQL Workbench.
2.  Connect to the intended MySQL instance.
3.  Review the script before execution.
4.  Execute the script and inspect the row-count, validation, and
    analytical result sets.
5.  Compare actual outputs with the expected results in
    `AtmoSync_SQL_Validation_Report.txt`.
6.  Capture execution evidence and update the report only after
    successful verification.

**Important:** The SQL script contains `DROP TABLE IF EXISTS` statements
and recreates project tables. It is a rebuild script. Do not execute it
in an environment containing table data that must be preserved. Use an
appropriate test database or back up required data first.

## 9. SQL execution status

The project validation report records that MySQL execution was pending
when the report was prepared. The expected results were independently
calculated from the workbook; they are not proof of successful SQL
execution. Update this section and the SQL validation report after
running the script and verifying the results in MySQL.

## 10. Current limitations and next steps

-   Replace example commodity details with verified shipment information
    if operational analysis is required.
-   Obtain missing market minimum/modal/maximum prices from a reliable
    source.
-   Verify route distances and obtain refrigerated transport quotations.
-   Add source URLs for datasets where authoritative sources are
    available.
-   Review the six vibration flags in context; do not treat statistical
    flags as confirmed sensor faults.
-   Execute the SQL script in MySQL and record actual results and
    screenshots.

------------------------------------------------------------------------

**Project:** AtmoSync\
**Category:** Data Analytics Internship Project


## Individual Contribution

My individual contribution to the AtmoSync project focused on SQL development, data analytics, data quality validation, and project documentation.

### Key Responsibilities

- Reviewed the supplied datasets and identified missing values, duplicate records, and potential data anomalies.
- Developed and enhanced the MySQL script for database creation, table definitions, data insertion, and validation.
- Implemented SQL queries for temperature, humidity, and vibration analysis.
- Developed market-price analytical queries to examine price movements, market comparisons, and price completeness.
- Implemented transportation-route analysis to identify missing route metrics and evaluate available cost information.
- Built additional data quality queries for timestamp consistency, sensor completeness, and data-status analysis.
- Prepared and improved the SQL, Excel, and Word validation reports.
- Updated the project README to document implementation details and project progress.

### Individual Focus

My primary focus was strengthening the SQL analytics and data validation components of AtmoSync while maintaining source-data integrity and documenting the project's findings and limitations.


## Technical Implementation

The AtmoSync project uses SQL-based data validation and analytical techniques to examine sensor telemetry, market prices, commodity information, and transportation routes.

### 1. Database and Table Implementation
- Created the database and defined tables for Sensor_Data, Commodity_Data, Market_Prices, and Transport_Routes.
- Inserted the supplied project records into the respective tables.
- Used appropriate data types and table structures to support validation and analysis.

### 2. Data Quality Implementation
- Implemented checks to identify NULL values and duplicate records.
- Validated sensor readings against expected physical ranges.
- Used timestamp comparisons to identify irregular intervals between consecutive sensor readings.
- Reviewed potential outliers using statistical screening without automatically modifying source records.
- Preserved missing values instead of inserting assumed or fabricated data.

### 3. Sensor Analytics
- Used aggregate functions to calculate minimum, maximum, and average sensor readings.
- Applied window functions such as `LAG()` to compare consecutive temperature, humidity, and vibration readings.
- Analysed daily trends and container-wise variations.
- Used `NTILE(4)` for quartile-based screening of potential statistical outliers.
- Developed queries to examine temperature changes, humidity variability, vibration patterns, and container stability.

### 4. Market Price Analytics
- Analysed price movements across available dates.
- Used `LAG()` to compare consecutive market-price observations.
- Calculated percentage changes where the required values were available.
- Examined price spreads, market summaries, and comparative rankings.
- Identified incomplete price records and retained missing values.

### 5. Transportation Route Analytics
- Reviewed route-level data completeness.
- Examined available distance and transportation cost information.
- Implemented cost-per-kilometre calculations where the required inputs were available.
- Identified missing route metrics that require verification from reliable sources.

### 6. SQL Techniques Used
- Aggregate functions: `COUNT()`, `SUM()`, `AVG()`, `MIN()`, and `MAX()`.
- Window functions: `LAG()`, `RANK()`, and `NTILE()`.
- Common Table Expressions (CTEs) to organize analytical queries.
- Conditional logic using `CASE WHEN`.
- NULL handling and safe calculations using `NULLIF()`.
- Grouping, filtering, sorting, and date-based analysis.

These implementations provide a structured approach to validating the supplied datasets and analysing the available information while maintaining data integrity.


## Challenges Faced

During the development and validation of AtmoSync, several data-related and analytical challenges were identified.

### 1. Missing Data
- Several market-price records had missing minimum, modal, and maximum price values.
- Transportation-route records were missing road distance and estimated transport cost.
- Some data-source URL values were unavailable.
- These missing values limited certain calculations and comparisons.

### 2. Simulated and Incomplete Information
- Sensor readings were simulated rather than collected from physical devices.
- Some commodity details contained example or placeholder information.
- This required careful interpretation of analytical results to avoid treating sample data as verified operational information.

### 3. Sensor Data Validation
- Validating timestamp continuity across multiple containers required comparing consecutive readings.
- Statistical screening identified potential vibration outliers that needed further review.
- Distinguishing potential anomalies from confirmed sensor faults was important to avoid incorrect conclusions.

### 4. Analytical Limitations
- Price movement and percentage-change calculations depended on the availability of valid market-price values.
- Transportation cost-per-kilometre calculations could not be completed for routes with missing distance or cost information.
- Statistical outlier flags required contextual review rather than automatic correction.

### 5. Maintaining Data Integrity
- Missing values were retained instead of replacing them with assumptions.
- Potential outliers were flagged for review without deleting or modifying the original records.
- Analytical findings and execution status were documented separately to distinguish expected results from verified SQL execution.

These challenges highlighted the importance of data completeness, validation, source reliability, and transparent reporting in analytics projects.


## Key Learnings

Working on AtmoSync provided practical experience in SQL development, data validation, and analytical problem-solving.

- Gained hands-on experience in designing database tables and working with structured datasets.
- Improved SQL skills through aggregate functions, joins, CTEs, and window functions.
- Learned to use `LAG()`, `RANK()`, and `NTILE()` for time-series comparisons, rankings, and statistical screening.
- Understood the importance of identifying missing values, duplicates, irregular timestamps, and potential outliers.
- Developed a better understanding of sensor telemetry and its application in supply-chain analytics.
- Learned to preserve source-data integrity and avoid making assumptions when information is incomplete.
- Improved technical documentation by maintaining SQL scripts, validation reports, and project README files.
- Strengthened analytical thinking by interpreting results and documenting limitations.

## Current Project Status

The project has completed its dataset review, validation analysis, SQL development, and documentation improvements.

### Completed
- Reviewed the supplied datasets and documented their structure.
- Performed data-quality checks for missing values, duplicates, timestamp continuity, and potential outliers.
- Developed SQL analytics for temperature, humidity, vibration, market prices, and transportation routes.
- Prepared and enhanced the project validation reports.
- Updated project documentation and the data dictionary.

### Pending / Future Improvements
- Execute the complete SQL script in MySQL and verify actual query outputs.
- Capture execution evidence and update the SQL execution report.
- Obtain verified market-price and transportation-route information.
- Replace example commodity details with reliable source information where available.
- Review potential vibration outliers using additional contextual data.

The project currently provides a structured SQL-based analytics and validation framework. Further improvements depend on verified source data and successful execution testing in MySQL.


## Project Execution and Reproducibility

The AtmoSync project follows a structured workflow to make dataset validation and SQL analysis easier to reproduce and review.

### Execution Workflow

1. Review the original project workbook and understand the available datasets.
2. Inspect dataset structure, column names, data types, and record counts.
3. Perform data-quality checks for missing values, duplicates, timestamp consistency, and invalid ranges.
4. Review potential statistical outliers without automatically modifying source records.
5. Prepare the database schema and SQL statements for the four core datasets.
6. Execute the SQL script in a suitable MySQL test environment.
7. Compare actual query outputs with the expected validation findings.
8. Document execution results, errors, and unresolved data issues.

### Reproducibility Guidelines

- Maintain the original source workbook separately from the validated copy.
- Keep SQL scripts and validation reports updated with project changes.
- Record the execution environment and MySQL version when testing is completed.
- Verify row counts and analytical outputs after SQL execution.
- Preserve missing values until reliable source information becomes available.
- Update project documentation whenever new validation checks or analytical queries are introduced.

### Verification Checklist

- [ ] Review database and table creation.
- [ ] Verify inserted row counts.
- [ ] Execute NULL and duplicate checks.
- [ ] Verify timestamp continuity.
- [ ] Review sensor analytics outputs.
- [ ] Review market-price and transportation analytics.
- [ ] Record actual MySQL execution results.

This workflow supports consistent testing, transparent documentation, and future improvements to the AtmoSync analytics project.

