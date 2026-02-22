# SQL/Open File Error?

- **Topic URL:** https://labautomation.io/t/sql-open-file-error/2267
- **Topic ID:** 2267
- **Total Posts:** 4

---

## [Question #1] Max G (@mgildemeister)
*Posted: 2023-10-05T17:41:26.234Z*

I’m trying to use a SQL command to reorder the columns in a csv I’m opening. I’ve verified that the SQL command will do what I want, however when I hit the File:Open command, I get “No value given for one or more required parameters.” It was working before I added the command string, is there additional information I have to add somewhere?

---

Context:  

[![image](images/2267_001_cb9d7622e70cecf33112db5ee2eef3a49f9d46b1.png)

image773×894 25.3 KB](images/2267_001_cb9d7622e70cecf33112db5ee2eef3a49f9d46b1.png "image")

  

[![image](images/2267_002_e558a852c1b4a434562fc9e8b0ab7ff3643695ab.png)

image997×619 24.8 KB](images/2267_002_e558a852c1b4a434562fc9e8b0ab7ff3643695ab.png "image")

  
(Also, can anyone explain what’s up with the leading characters in the table preview here?)  
And the command string is:  
SELECT \*, RIGHT(SourcePlate, 1) AS RightChar, LEN(SourcePlate) AS Length FROM [random#csv] ORDER BY SourcePlate, Length, RightChar

---

## [Reply #2] Fernando (@FEPrecedeBio)
*Posted: 2023-10-05T18:35:23.907Z*

[@mgildemeister](/u/mgildemeister) I don’t know if this will solve the problem, however here are two things that I learned over time: 1) Long file paths like the one I see here can be an issue, including file names with spaces in it 2) Characters like #, $, % etc. in the SQL statement make it fail.

---

## [Reply #3] Claire Greenwood (@ClaireGreenwood)
*Posted: 2023-10-06T12:13:59.627Z*

Hello,

A couple of points here:  
• In your first screenshot, Column Name row 1 is 1 rather than “SourcePlate”, so this might cause an error; I believe the column name also needs to be a string.  
• The weird leading characters are Byte Order Marks (BOM), which I’ve seen before when converting Excel files to .csv. There might be a specific way to convert the file or a specific csv format which prevents this from happening, or you can open the .csv in a text editor and delete them manually.  
• Lastly, for your command string, I’d recommend starting with the most simple command possible and then incrementally adding to it and testing throughout. This helps a lot with troubleshooting as any error messages are more informative!

Hope that helps,

Claire

---

## [Reply #4] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-10-06T17:45:31.546Z*

Hi [@mgildemeister](/u/mgildemeister) ,

The SQL Command works as written, however the File: Open command needs to be modified so that the schema.ini generated when the file is opened contains the column headers for the two temporary columns listed in the SQL command (RightChar and Length), see below:

[![image](images/2267_001_5efff417631f62eb0362d24dbebf0081d8d6b72f.png)

image524×521 15.7 KB](images/2267_001_5efff417631f62eb0362d24dbebf0081d8d6b72f.png "image")

![image](images/2267_002_742fdf0951b2501966597e7f4d464b2c2bf09208.png)

After the appropriate schema file is generated, the columns don’t need to be listed in the File: Open command, though it doesn’t hurt anything to have them there. The schema.ini being accurate is required to use SQL commands on Structured Text Files in VENUS.

Thank you,  
Dan

---
