# Writing in an Excel file

- **Topic URL:** https://labautomation.io/t/writing-in-an-excel-file/6676
- **Topic ID:** 6676
- **Total Posts:** 8

---

## [Question #1] Heiko Schwederski (@Heiko)
*Posted: 2025-10-06T09:12:41.124Z*

Hey,  
I am writing a method, where the Hamilton is pipetting, and while doing that it measures the height and writing that into the Excel file that was also used to get other informations (what wells to use etc.)  
Now my problem are 2 things, first it writes always at the end where it stopped before. So for example, if I let it run once with 10 wells, it will write in row 2-11, but if I delete the data (even turn off everything) in the next run it will continue in row 12. Is there a way to tell the system to always start at row 2?  
Second if I only use 4 wells it will write 8 points, where the last four are just zeros, is there a way to prevent this?

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-10-06T17:13:42.514Z*

Hi [@Heiko](/u/heiko),

For the first question regarding always writing to the latest row of a file, there are two things going on:

1. The File:Open command is set to “Mode: Append”, which means anytime the file being written to is opened, it will always start writing at the end of the file. The end of the file is always going to be the row after the last row containing data (in your example, the end of file would be row 11). If you switch this mode to “Write”, then the file will be overwritten each run and the data will start at the first row below the column headers (in your example, row 2).

![{FB191D00-DDDA-4542-83D1-EC62EF64B386}](images/6676_001_6accd6f8b4b7042af2750ffeeba613e0cd44ccfe.png)

2. When working with Excel, how you delete any existing data will affect the end of the file. If you only select the data in the cells then hit delete, the data gets emptied from the cells, but the file still considers those rows to contain “empty” data. This is what leads to the file writing to start at row 12. If you delete the rows themselves then the file recognizes those rows as removed and will begin writing at the beginning of the file.

![{DD80FFB5-4C55-45B8-8A91-5350D07E7F55}](images/6676_002_3761c93809f0bea090ae37b063ecea36fc282592.png)

For your second question, there are a number of ways to go about only writing a set number of values to the file, but how to go about it depends on how your method is written. One option is to use a conditional statement (If, else) that checks the value being written to the file, and only write if it’s not equal to 0:

[![{60371F7B-4AC8-4C9F-A877-933DD2701E9B}](images/6676_003_b88fb350dc0a8a3e33538aedbfd440a02eb8d7d0.png)

{60371F7B-4AC8-4C9F-A877-933DD2701E9B}344×113 6 KB](images/6676_003_b88fb350dc0a8a3e33538aedbfd440a02eb8d7d0.png "{60371F7B-4AC8-4C9F-A877-933DD2701E9B}")

Thank you,  
Dan

---

## [Reply #3] Heiko Schwederski (@Heiko)
*Posted: 2025-10-09T08:00:28.731Z*

Hey Dan,  
thank you for your answer, sadly that did not work, it still writes in the last used row.  

[![1000009782](images/6676_001_964abc1f9d9fe3ead3e4326394de81c29a7acda2_2_376x500.jpeg)

10000097821920×2550 1.16 MB](images/6676_001_964abc1f9d9fe3ead3e4326394de81c29a7acda2_2_376x500.jpeg "1000009782")

  
Here is the open method I am using (sorry it’s only a screenshot, our company blocks this website so I do everything in my cellphone)  
If it might help this is the rest of the block that writes the values:  

[![1000009784](images/6676_002_33028caa8fbd4c4bd634b4de27091a51255c103f_2_663x500.jpeg)

10000097841920×1446 200 KB](images/6676_002_33028caa8fbd4c4bd634b4de27091a51255c103f_2_663x500.jpeg "1000009784")

Heiko

---

## [Reply #4] Sorro (@Sorro)
*Posted: 2025-10-09T09:37:02.505Z*

Can you try it again and place the open and close command for the file inside the loop?

---

## [Reply #5] Heiko Schwederski (@Heiko)
*Posted: 2025-10-09T10:57:08.558Z*

Hey, no that did not change anything

---

## [Reply #6] Sorro (@Sorro)
*Posted: 2025-10-09T13:03:48.526Z*

Alternatively, if you’re familiar with SQL commands, you could use the UPDATE function.

---

## [Reply #7] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-10-09T13:59:46.867Z*

Hi [@Heiko](/u/heiko),

Due to some changes in how the Jet Engine handles overwriting data, this technique will no longer work. I was unaware of this, so apologies for the incorrect information.

Sorro’s suggestion regarding use of SQL commands would work here, but there are other options as well:

1. Delete the file at the start of each run using the [HSLExtensions](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%2520Libraries%252FHSLExtensions.Setup_v1.1.0.zip&mode=grid) File Library, which contains a Delete function.
2. Create a new file for reach run, which can be done by adding a unique identifier to the ‘str\_File’ variable. Most common is a time/date, which can be retrieved at runtime using the default HSLTimLib. Another option is the run’s GUID (the code attached to a trace file name) which can be retrieved using the default HSLUtilLib’s ‘GetUniqueRunId’ function.

Thank you,  
Dan

---

## [Reply #8] Heiko Schwederski (@Heiko)
*Posted: 2025-10-10T06:47:52.510Z*

Hey,  
thanks both to [@Sorro](/u/sorro) and [@DanHartman\_Hamilton](/u/danhartman_hamilton), the suggestion with the SQL code finally did the trick. The suggestion with the deleting and creating sadly dies not work for us, since I need the data inside the Excel file which is also used to get all other informations like plate ID and positions.  
Again thanks a lot!  
Best regards  
Heiko

---
