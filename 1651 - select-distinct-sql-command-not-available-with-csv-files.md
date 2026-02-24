# SELECT DISTINCT SQL Command Not Available with .CSV Files

- **Topic URL:** https://labautomation.io/t/select-distinct-sql-command-not-available-with-csv-files/1651
- **Topic ID:** 1651
- **Total Posts:** 3

---

## [Question #1] Gellator (@Gellator)
*Posted: 2023-06-08T22:10:41.794Z*

I was wondering if this was a known issue or if there is a work around besides changing the file type.

Currently I am trying to read a .CSV file and get all of the Distinct Plate Barcodes. While I can do this with no issue on .xlsx files with .CSV files I’m getting a piacular error on the File: Read command.

![image](images/1651_001_9257a888ff8d0d5f278a2304457e15b52d67abf1.png)

SQL Command:  
“SELECT DISTINCT SourcePlateLabID FROM [Database\_UploadDUMMY#csv]”

File Open Command:  

[![image](images/1651_002_9c134e368b0b43e12ee46e96035b2e2020acc6f6_2_474x500.png)

image543×572 55.7 KB](images/1651_002_9c134e368b0b43e12ee46e96035b2e2020acc6f6_2_474x500.png "image")

While I am able to use other commands such as SELECT \* FROM with .CSV files this DISTINCT command seems to be of issue with the file

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-06-09T14:10:26.275Z*

[@Gellator](/u/gellator) - For that SQL query to function, the file open command must be structured to only specify the column of interest (where unique records are being requested), as the query can only return distinct values from one column and wont know what to do with the other data fields in the schema.

The same behavior should be observed for both Excel workbooks (.xls and .xlsx) and CSV files.

-Nick

---

## [Reply #3] Gellator (@Gellator)
*Posted: 2023-06-09T16:11:31.941Z*

Gotcha, Thank you for the clarification. This makes a lot of sense given that the distinct command is essentially a explicit return that the RunData column has no data to populate it.

---
