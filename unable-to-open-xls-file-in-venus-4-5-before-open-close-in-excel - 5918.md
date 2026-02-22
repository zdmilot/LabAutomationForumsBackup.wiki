# Unable to open .xls file in Venus 4.5 before open/close in Excel

- **Topic URL:** https://labautomation.io/t/unable-to-open-xls-file-in-venus-4-5-before-open-close-in-excel/5918
- **Topic ID:** 5918
- **Total Posts:** 13

---

## [Question #1] Henning Gram Hansen (@HenningGramHansen)
*Posted: 2025-04-23T13:32:56.745Z*

Hello,

We are generating .xls worklist files using python - and we are unable to open the file in Venus before the Excel file has been opened and closed in Excel (even without saving). Does anyone know how to fix this issue?

[![Capture](images/5918_001_13690f4cea179e5c0e27734b383d8ca445de4b32.jpeg)

Capture406×213 12.8 KB](images/5918_001_13690f4cea179e5c0e27734b383d8ca445de4b32.jpeg "Capture")

---

## [Reply #2] Fernando (@FEPrecedeBio)
*Posted: 2025-04-23T20:10:10.914Z*

Are you closing the Workbook/File in the python script after writing to the file?

---

## [Reply #3] Henning Gram Hansen (@HenningGramHansen)
*Posted: 2025-06-16T07:34:21.205Z*

Not really sure what to answer ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=13 ":slight_smile:") But we have made a generic code snippet of what the python script does (see below). The xls output file is not recognized/parsed, when using the Column Specification Helper in the “File Open - New” step:  

[![image](images/5918_001_368eeebebca8eaad3786a2708833bbb8cf5ee4bd.png)

image511×143 5.63 KB](images/5918_001_368eeebebca8eaad3786a2708833bbb8cf5ee4bd.png "image")

But after opening and closing the output file in Excel, the file format is recognized/parsed:  

[![image](images/5918_002_d63f04f9452449ad6fb9645c178b27e2f3c537aa.png)

image666×153 6.68 KB](images/5918_002_d63f04f9452449ad6fb9645c178b27e2f3c537aa.png "image")

**Code snippet:**  
import pandas as pd  
import xlwt  
data1 = {  
‘Name’: [‘Alice’, ‘Bob’, ‘Charlie’],  
‘Age’: [25, 30, 35],  
‘City’: [‘New York’, ‘Los Angeles’, ‘Chicago’]  
}  
df1 = pd.DataFrame(data1)

df1.to\_excel(‘my\_worklist.xls’, engine=‘xlwt’, index = False)

---

## [Reply #4] Dominik Buchner (@dominik.b)
*Posted: 2025-06-18T03:56:47.744Z*

try exchanging xlwt with openpyxl. alternatively, push the data from pandas to csv and read that. both should work.

best  
Dominik

---

## [Reply #5] Henning Gram Hansen (@HenningGramHansen)
*Posted: 2025-06-18T06:38:50.316Z*

Thanks for the suggestions.

Exchanging xlwt with openpyxl gave rise to the following error when opening the Excel file (see code snippet below):  

[![image](images/5918_001_3ef3e08275bed620d00399366cdcce486fffd8e2.png)

image1093×136 3.35 KB](images/5918_001_3ef3e08275bed620d00399366cdcce486fffd8e2.png "image")

We would like to keep using Excel sheets/files for our worklists - so the csv format is not our preferred option.

**Code snippet:**  
import pandas as pd  
import openpyxl  
data1 = {  
“Name”: [“Alice”, “Bob”, “Charlie”],  
“Age”: [25, 30, 35],  
“City”: [“New York”, “Los Angeles”, “Chicago”]  
}  
df1 = pd.DataFrame(data1)

df1.to\_excel(“my\_worklist2.xls”, engine=“openpyxl”, index = False)

---

## [Reply #6] Dominik Buchner (@dominik.b)
*Posted: 2025-06-18T11:20:49.077Z*

Have you tried saving it as .xlsx and opening it anyways with VENUS? At least for my installation that works fine.

---

## [Reply #7] Henning Gram Hansen (@HenningGramHansen)
*Posted: 2025-06-18T11:41:27.123Z*

Can you share how you open an .xlsx file in VENUS? And were you able to reproduce my problem with the .xls file?

---

## [Reply #8] Dominik Buchner (@dominik.b)
*Posted: 2025-06-18T13:32:07.821Z*

Uh sorry, I remembered it wrong. What I do is open xlsx via VENUS, do whatever modification is needed for that run, than transfor this to csv for ingesting it into VENUS. That way you have identical worklist in .xlsx and csv. Some overhead, but should work. Why does it have to be .xls?

---

## [Reply #9] Henning Gram Hansen (@HenningGramHansen)
*Posted: 2025-06-18T15:06:13.393Z*

As far as I know, xls in the only Excel file format that is compatible with VENUS (at least in ver4.5). That is why we are stuck with xls and not xlsx. How do you open xlsx files in VENUS?

---

## [Reply #10] Dominik Buchner (@dominik.b)
*Posted: 2025-06-20T05:11:23.030Z*

Hi there,  
you can run any program via shell (CMD) as long as it is registered in Path.

![](images/5918_001_0f95de5840ff0771b84ea77cfa42a1e98b4f1614.png)
[Medium – 31 Dec 21](https://havish-madhvapaty.medium.com/start-excel-using-the-command-prompt-e74d687d98b7 "08:10AM - 31 December 2021")

![](images/5918_002_2fbcb50b600f6b1b62e8c278b08eecd56fabe81d_2_690x475.jpeg)

### [Start Excel using the Command Prompt](https://havish-madhvapaty.medium.com/start-excel-using-the-command-prompt-e74d687d98b7)

As a user you get more control over the way you open Excel.

Reading time: 2 min read

Then, after the modification and saving, you can check if the command sends exit code 1 and after verification run your python script that generates the csv.

---

## [Reply #11] Henning Gram Hansen (@HenningGramHansen)
*Posted: 2025-06-20T06:54:24.813Z*

Thanks - but this is not really the kind of solution I am looking for. I would like to be able to open and read the generated xls file directly in VENUS.

Anyone from the Hamilton team who is able to help with this isue? For example, [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton), [@NickHealy\_Hamilton](/u/nickhealy_hamilton)?

---

## [Reply #12] Matthew Smith (@MatthewSmith_Hamilton)
*Posted: 2025-06-20T13:21:23.703Z*

Hello,

While I do not know the ins and outs of your python script, Venus should be able to open an excel file with ease. In fact, within the realm of Venus you should be able to open up an excel file, leave it open, and then be able to open it up again. My hunch is that somehow the file is still open with a “locked for editing” feature enabled when you go to access it in Venus.

So I wonder what would happen if in Venus you used the HSL extensions file library to make a copy of the file you need (to somewhere within the Hamilton folder perhaps) and then used file handling to read that copy of the file.

Matt

---

## [Reply #13] Henning Gram Hansen (@HenningGramHansen)
*Posted: 2025-07-11T08:42:37.069Z*

Hi Matthew. Thanks for the suggestion. I have not tried your suggestion - but ended up using the HSL\_XLS\_Converter library suggested by my colleague [@benjaminwohl](/u/benjaminwohl).

Our python script now generates xlsx files and the HSL\_XLS\_Converter library converts the xlsx file to xls - and then the xls file is being opened and read by VENUS. It is a bit slow (takes 5 seconds per worklist file) - but it works.

Long term solution: We plan to upgrade to VENUS 6 soon which is compatible with xlsx:  

[![image](images/5918_001_3cb4392a88c42a035006f2c0ec0de898a9632c91.png)

image356×138 4.07 KB](images/5918_001_3cb4392a88c42a035006f2c0ec0de898a9632c91.png "image")

---
