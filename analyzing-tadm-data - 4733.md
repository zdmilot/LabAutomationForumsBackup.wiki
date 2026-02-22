# Analyzing TADM data

- **Topic URL:** https://labautomation.io/t/analyzing-tadm-data/4733
- **Topic ID:** 4733
- **Total Posts:** 6

---

## [Question #1] Erik (@EH421)
*Posted: 2024-10-18T18:05:31.176Z*

I have TADM install and have enabled it in VENUS. I have the .mdb file from the TADM measurements, but I’m unsure how to anaylze the data. Seems like the programmer’s manual says I need the VENUS M software? Can anyone give me guidance on viewing these TADM graphs from the file. thanks

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-10-18T18:25:16.596Z*

Hi [@EH421](/u/eh421)

I strongly recommend reviewing the [TADM Programmer’s Guide](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Guides%2F624031_03_TADM_Programmers_Guide.pdf&mode=grid) which is available on the [Hamilton Materials Share](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2) for the forum.

Within the content within the manual, you will find instruction on how to access TADM data as well as how to interpret the curves.

Additionally, if you search for TADM as a subject using the forum search feature, you will find some threads that might be of interest as this topic gets brought up on a regular basis. Some good discussion to read through if interested.

Thanks.

-Nick

---

## [Reply #3] Erik (@EH421)
*Posted: 2024-10-18T18:42:03.158Z*

Here is the liquid class opened in liquid editor. The button to “add from run” is greyed out so I can’t select TADM data to look at.

[![image](images/4733_001_78a555f9ad13e79f258d4b7e9aa0a8024f6bd5c8_2_690x382.png)

image1255×696 47.8 KB](images/4733_001_78a555f9ad13e79f258d4b7e9aa0a8024f6bd5c8_2_690x382.png "image")

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-10-18T19:37:38.188Z*

Are the TADM run transfer .mdb database files still in the default Logfiles folder?

For curves from runs to be present, the editor must find .mdb files in the Logfiles folder with entries that contain the liquid class of interest.

Thanks.

---

## [Reply #5] tarun.chapman (@tarun.chapman)
*Posted: 2024-10-20T01:01:18.448Z*

Theres a wonderful software called TADMCurveExporter which is an executable that allows you to export from the mdb file into an excel or csv file, for you to then easily visualise the curves. One quirk it has is that before you can insert graphs you’ll need to go to the excel review tab and click unshare workbook. I believe [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) was where I got the exe from, though I may be wrong

---

## [Reply #6] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-10-21T15:12:30.257Z*

[@EH421](/u/eh421)

As it turns out, this is a previously unknown bug with the installation of default SlimTipFilter liquid classes. Default liquid classes are not supposed to have TADM enabled, as their read only property prevents viewing curves in the editor. This issue has been reported to our software team. Thanks for bringing it to our attention.

To overcome this moving forward, simply make a copy of the default liquid class (re-named), and update the reference to the LC in the pipetting steps of your method which use it.

[![image](images/4733_001_ab0171b0d335e3a4bf540833b3a4ae072c4d6792_2_690x174.png)

image1282×324 28.4 KB](images/4733_001_ab0171b0d335e3a4bf540833b3a4ae072c4d6792_2_690x174.png "image")

[@tarun.chapman](/u/tarun.chapman) - All files shared by Eric are publicly accessible for download on the [Hamilton forum materials share](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&mode=grid), which is intended to be used as a centralized hub of sharable Hamilton and VENUS related files for forum users.

The TADM export application can be found in the GUI ands and Tools section.

[![image](images/4733_002_8879af7fc91054f6dc439074bfc772df1cdd9aa4_2_517x253.png)

image941×462 19.6 KB](images/4733_002_8879af7fc91054f6dc439074bfc772df1cdd9aa4_2_517x253.png "image")

Thanks.

-Nick

---
