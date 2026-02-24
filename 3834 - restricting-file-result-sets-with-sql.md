# Restricting file result sets with SQL

- **Topic URL:** https://labautomation.io/t/restricting-file-result-sets-with-sql/3834
- **Topic ID:** 3834
- **Total Posts:** 6

---

## [Question #1] NFred (@NFred)
*Posted: 2024-06-14T12:47:55.633Z*

I’m tackling next the feat of restricting/choosing values from an input file by filtering it with SQL commands. I managed to query a file and Write the results into another file(is it an actual file or just a table inside Venus?). How can I now access that file/table with the filtered results? How can I trace what’s in it?

Also it seems that when I run the protocol again, I get an “Table ‘xxxx’ already exists”- error. I guess this returns to the question about where and what that table is? And how to re-use the same protocol without changing the table name?

Thanks!

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-06-14T17:39:49.064Z*

Hi [@NFred](/u/nfred),

In order to assist more, can you please supply a screenshot of your file handling code and the specific SQL command you are using. File handling like this can have several ways to achieve the same goal, which can lead to issues if processes start working against each other.

Thank you,  
Dan

---

## [Reply #3] NFred (@NFred)
*Posted: 2024-06-17T08:12:29.091Z*

[![Screenshot 3](images/3834_001_7cc6a60369ebfe010355e43ebfe0e49ddb9cd05c_2_690x270.png)

Screenshot 31075×422 81.7 KB](images/3834_001_7cc6a60369ebfe010355e43ebfe0e49ddb9cd05c_2_690x270.png "Screenshot 3")

  

[![Screenshot 2](images/3834_002_cae7f7ef3f963c931de093dcd0d90c842496d239_2_690x237.png)

Screenshot 21607×553 125 KB](images/3834_002_cae7f7ef3f963c931de093dcd0d90c842496d239_2_690x237.png "Screenshot 2")

  

[![Screenshot 1](images/3834_003_d3b53e0846680815f819218f8b2252adae5af946_2_690x235.png)

Screenshot 11792×612 89.2 KB](images/3834_003_d3b53e0846680815f819218f8b2252adae5af946_2_690x235.png "Screenshot 1")

Hi Dan, here are the screenshots. So basically I’m just testing out how to query some values out of an input file, in order to then later be able to refer to that new set for liquid handling conditionals. It seems to work the first time around but then I get that “already exists”-prompt.

Thanks!

---

## [Reply #4] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-06-17T15:51:48.121Z*

Hi [@NFred](/u/nfred),

Thank you for sharing these screenshots. To answer your original questions:

1. *How can I now access that file/table with the filtered results?*  
   Since you are reading from/writing to the same file Excel file, the new table with filtered results should exist on a second sheet within that file that looks like this:  
   ![image](images/3834_001_02d4340d795aac7c391f6ca3cb14f2a317e2a10e.png)
2. *How can I trace what’s in it?*  
   There are two options here. First, the information can be traced at the same time the file is being read by adding Trace commands between the File:Read and File:Write commands. Second, the newly written table can be read in to VENUS again and traced at that time.
3. *“Table already exists error”*  
   This error occurs because after the first time the method is run, the table is created and exists. If you choose not to change the table name between runs, then you will either need to delete the table at the end of the run, or change the syntax used for the table name (i.e. remove the space character or replace it with an underscore). Note that if you choose the latter option, the table data won’t be overwritten with each run, instead new data will be appended to the previously existing data.

Thank you,  
Dan

---

## [Reply #5] NFred (@NFred)
*Posted: 2024-06-18T05:27:49.799Z*

Thanks so much [@DanHartman\_Hamilton](/u/danhartman_hamilton) ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

A couple more questions:

- how would I delete the created table automatically after a run? Is there a way to include this in the protocol?
- Is there a way to create multi-column arrays, an array of arrays, in Venus? I am thinking which would be the preferred way to store several different values, like the volume and the destination well, for a single sample read from an input file; to make a new table with SQL query or store them in an array (if this is possible?).

---

## [Reply #6] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-06-18T14:24:36.022Z*

Hi [@NFred](/u/nfred),

1. I’m not aware of a way to fully delete a sheet/table from an Excel file automatically using VENUS, however it is possible to clear all the data from the sheet/table. This will still allow re-use of the table name as long as the syntax is properly handled. To clear the sheet/table data, add a File:Open command at the end of the method like the one in the image below, noting the SQL command string:

![image](images/3834_001_b9268a0f1acf763d8652fb8593cbcb2707b92056.png)

[![image](images/3834_002_aa7acacd97abd65798f1b4f322b876849a5349dd.png)

image742×119 8.06 KB](images/3834_002_aa7acacd97abd65798f1b4f322b876849a5349dd.png "image")

2. VENUS doesn’t natively support multi-dimensional arrays, however the HSL Extensions library has functions to handle 2D and 3D arrays. The HSL Extensions library installer can be downloaded at this [link](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FHSLExtensions.Setup_v1.1.0.zip&mode=grid). The installer will add a “HSLExtensions” folder to the “HAMILTON\Library” folder which contains multiple libraries, including the 2D and 3D array libraries.

Thank you,  
Dan

---
