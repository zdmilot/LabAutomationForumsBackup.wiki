# Access to LiquidClass database

- **Topic URL:** https://labautomation.io/t/access-to-liquidclass-database/1446
- **Topic ID:** 1446
- **Total Posts:** 12

---

## [Question #1] Gil (@sgils)
*Posted: 2023-04-27T23:53:01.985Z*

Hello!

I’m trying to access the LiquidClass database (for backup and to query programmatically). It appears to be encrypted, any chance someone has the password?

Thanks!  
Gil

---

## [Reply #2] Gareth Price (@Gareth)
*Posted: 2023-04-28T08:25:55.976Z*

Hi Gil,  
It may be something that you’ve set on installation? Our “C:\Program Files (x86)\HAMILTON\Config\ML\_STARLiquids.mdb” database is unencrypted.

---

## [Reply #3] max (@max)
*Posted: 2023-05-08T04:01:58.624Z*

By the way, is it possible to export the recorded tadm curve from the .mdb into a .txt or Excel and which tool to use? With Microsoft Access I am only able to read meta information.  
Cheers  
Max

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-05-08T21:20:11.845Z*

[@max](/u/max) - Yes, there is an application that will export the pressure data into a table format (Excel or .csv)

If you look in the GUI and Tools folder of [Eric’s material’s share](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20GUIs%20and%20Tools&mode=grid), you will find a download link to ‘TADMCurvesExport.zip’. Contained within is an executable that parses the .mdb log files which contain the TADM data of each run (where there are used liquid classes that have TADM enabled), as well as a supplementary help file.

[![image](images/1446_001_78bded0a7b2dcc6743d9aeaac83a51f1ff14c4ff.png)

image802×507 13.4 KB](images/1446_001_78bded0a7b2dcc6743d9aeaac83a51f1ff14c4ff.png "image")

Note that to use the Excel export option, Excel must be installed as an application on the PC using the TADM exporter application. The Access Jet engine or Excel viewer application that install with VENUS will not work on their own.

There is also an additional aspiration and dispense step tracking library available that wraps around this application (as it can be called from command line), which can export curves into images at runtime. If there is any interest in this library, I can follow up in a separate post with more context and instruction.

-Nick

---

## [Reply #5] Gareth Price (@Gareth)
*Posted: 2023-05-08T23:55:07.225Z*

Not wanting to speak for anyone else, but learning more about TADM would always be interesting to me.

---

## [Reply #6] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-05-09T20:41:13.434Z*

Within the libraries section of the Hamilton materials share, you will find a download link to a pkg file named ‘TADM\_Export\_Curves’. This will import a custom library (SMT) that has some helpful functions for generating run/sample reports based off of aspiration and dispense step data, and some functions that leverage the above mentioned TADM export tool to export and plot TADM curves for transfers of interest at run time.

The library will import to:  
<install>\HAMILTON\Library\TADM Export Curves

The essential functions for reporting channel TADM data are highlighted below (but there are additional reporting functions and the TADM MPH96 is supported as well):

![image](images/1446_001_ef7bb02631a989c16876ecbe74a9e43aff63b37e.png)

**STEP 1 (capture transfer data):**  
For any transfers using a TADM enabled liquid class that you may want to export later in the run, the first step is to use one of the ‘TransferReport’ functions after an aspiration and dispense:

[![image](images/1446_002_5a47ec49f16f21a5dd1af05337fdd1d8bbb93d26.png)

image1268×263 24.1 KB](images/1446_002_5a47ec49f16f21a5dd1af05337fdd1d8bbb93d26.png "image")

[![image](images/1446_003_ab1896447e5b189bec1e8f34f6cb8b804d67b43c.png)

image1245×533 24.9 KB](images/1446_003_ab1896447e5b189bec1e8f34f6cb8b804d67b43c.png "image")

This requires the step return data from the aspiration and dispense:

![image](images/1446_004_fae644e4e3e71ad063e2df4de844b7451ddc8a7f.png)

This function will append all relevant aspiration and dispense data to an Excel workbook. Typically you will want to append to this file at each transfer, and it is essential you call the ‘Wait For TADM Upload’ step before appending to the report file, as it requires essential transfer metadata to be updated in the run TADM .mdb logfile before appending the run report.

Even if you aren’t interested in exporting TADM data, this reporting function has many advantages, as it also captures and parses any relevant error code data, while also updating run reports in real time as runs progress. The report function does not require that the liquid class is TADM enabled either, it just wont be exported if that function is called. I use this reporting function frequently.

**STEP 2 (export TADM curves):**  
Finally, once all the transfers of interest have occurred, or at the end of the run, you will call one of the three TADM export functions in the library (I will usually include this in the OnAbort tab)  

[![image](images/1446_005_8b2e5227be88f1e0b0e5a71263950dade9469a02_2_517x160.png)

image1033×321 16 KB](images/1446_005_8b2e5227be88f1e0b0e5a71263950dade9469a02_2_517x160.png "image")

This will parse all the TADM-qualified transfers in the run report file of interest, and generate images of aspiration and dispense curves for each volume/liquid class combination, and added to the run report workbook. Again, this requires Excel to be installed locally as an application.

-Nick

---

## [Reply #7] max (@max)
*Posted: 2023-05-10T18:31:16.970Z*

Thank you so much

---

## [Reply #8] Gareth Price (@Gareth)
*Posted: 2023-05-12T09:03:32.333Z*

Thanks Nick! Really interested in the report function, especially if it can be used for non-TADM data too.

I think we should have a wiki with all the helpful guides you are writing as replies!

---

## [Reply #9] max (@max)
*Posted: 2023-05-26T12:49:22.857Z*

Hi Nick,  
the downloadable .zip contains an .exe instead of a smt.  
could you please provide the library?  
thanks in advance  
Max

---

## [Reply #10] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-05-26T13:06:38.919Z*

Hi Max,

There are separate links for the exporter application executable and the library. Please check the link below.

[TADM\_Export\_Curves.pkg](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FTADM_Export_Curves%20211103.pkg&mode=grid)

-Nick

---

## [Reply #11] max (@max)
*Posted: 2023-05-30T05:24:06.329Z*

Hi Nick,  
so sorry, did not recognize that.  
Works now, thanks a lot.  
Cheers  
Max

---

## [Reply #12] Kees (@Kees)
*Posted: 2025-03-11T12:25:29.416Z*

Hi Hamilton team,

It seems this submethod works great for parsing the curve picture into the report file. Is it also possible to add the csv/xls curve data into the report file instead of just the pictures?  
I was thinking of a quick fix to combine different Excel files and append sheets from another one, however I cannot seem to find an option available in the Excel libraries.

Regards,  
Kees

---
