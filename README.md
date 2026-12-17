#TfL Databricks project

###Raw Data Files

The following CSV files have been uploaded to the raw volume within the tfl schema in Databricks:

- Journey Data Exract:
    - 01 March 2026 - 15 March 2026
    - 15 March 2026 - 31 March 2026
    - 01 April 2026 - 15 April 2026
    - 16 April 2026 - 30 April 2026
    - 01 May 2026 - 16 May 2026
    - 17 May 2026 - 31 May 2026

###Data Storage

The raw CSV files are stored in the following Databricks volume:
/Volumes/workspace/tfl/raw/

These files represent the raw source data for the project.

##Data Issues

In the journey data from 01/03/26 - 15/03/26, the following data features were explored:

- 353765 rows
- No columns had any null values
- Journey IDs were unique
- Date columns were formatted as: YYYY-MM-DD MM:HH, with the minimum date being 01/03/26, and the maximum date being 16/03/26.
