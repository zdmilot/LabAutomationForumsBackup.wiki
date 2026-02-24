# Microsoft Access and SQL in "file open"

- **Topic URL:** https://labautomation.io/t/microsoft-access-and-sql-in-file-open/5465
- **Topic ID:** 5465
- **Total Posts:** 10

---

## [Question #1] Wictor  (@WictorGummesson)
*Posted: 2025-01-31T15:09:52.822Z*

Hello,  
I am getting an issue where im prompted with:

“The Microsoft Access database engine could not find the object ‘C:\Users\name\Downloads\test.xlsx’. Make sure the object exists and that you spell its name and the path name correctly. If ‘C:\Users\name\Downloads\test.xlsx’ is not a local object, check your network connection or contact the server administrator.”

This only happens when I try to call an SQL command in the “file open”. without this step I can run my method successfully.

Anyone knows what the error prompt means and what I am missing?

Have a nice weekend!

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-01-31T16:04:04.877Z*

Hi [@WictorGummesson](/u/wictorgummesson) ,

Could you include a screenshot of the steps you are using to open the file? Specifically, the SQL command being used.

---

## [Reply #3] Gareth Price (@Gareth)
*Posted: 2025-02-01T13:57:29.917Z*

Are you trying to use the access file open tab with an xlsx?

---

## [Reply #4] Wictor  (@WictorGummesson)
*Posted: 2025-02-03T10:17:41.082Z*

Hi,  
For some reason my screen capture did not post here. Adding some additional pictures of trace + method without SQL and with (without works).

Some more background: I am creating a hit pick based on xlsx. file import. The issue im trying to work around arises when I want to use the following SQL command:

“SELECT \* FROM [fileplaceholder.xlsx] WHERE [Volume] > 10”

To allow for imported variable instead of just one file I found this post which I tried to adapt to my protocol: [SQL Command from variable worklist - #6 by DanHartman\_Hamilton](https://labautomation.io/t/sql-command-from-variable-worklist/2694/6)

I followed this as precisely as I could trying to use concat, replace and getfilename to work around that I have variable file names (opened from a dialogue).  
Original protocol:  
![image](images/5465_001_ae8f8293671835722c090372fc5dfd7a4bc6c1ff.png)  

[![image](images/5465_002_c3e319970f3df48fa5aa1f189076cf1b228ee334.png)

image706×394 25.4 KB](images/5465_002_c3e319970f3df48fa5aa1f189076cf1b228ee334.png "image")

  

[![image](images/5465_003_66f236f7b5bdab28c0304f44b9b36bf74e181883_2_690x68.png)

image1859×184 60.7 KB](images/5465_003_66f236f7b5bdab28c0304f44b9b36bf74e181883_2_690x68.png "image")

I am still learning so most likely im missing something obvious.

---

## [Reply #5] Gareth Price (@Gareth)
*Posted: 2025-02-03T12:08:12.564Z*

Hi, does the file open step look like this?

![image](images/5465_001_c13597460cd9b9b8b1aa17dcb4e38c10ee18776c.png)

or like this

![image](images/5465_002_50c8d184df5be40d93510352c163a4d65d39bf65.png)

---

## [Reply #6] Wictor  (@WictorGummesson)
*Posted: 2025-02-03T12:11:56.728Z*

Hi Gareth,

This is the file open step:  

[![image](images/5465_001_f0031986fc85ced5bb9e3d211036819fc00bebc5.png)

image512×568 12.1 KB](images/5465_001_f0031986fc85ced5bb9e3d211036819fc00bebc5.png "image")

---

## [Reply #7] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-02-03T12:17:15.671Z*

Hi [@WictorGummesson](/u/wictorgummesson) ,

Thanks for the screenshots. It looks like your FROM references the file name. For XLSX files you use the sheet name that you are reading. So your SQL should look like:

SELECT \* FROM [Test] WHERE VOLUME > 10

---

## [Reply #8] Wictor  (@WictorGummesson)
*Posted: 2025-02-03T12:35:27.857Z*

Hello Brandon,

I understand. Is there a way to access a sheet name or would the sheet name always have to be the same? I would probably just name it Sheet1 as it is the standard when creating xlsx files if its not doable.

Thank you for the help!

---

## [Reply #9] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-02-03T14:10:35.528Z*

Hi [@WictorGummesson](/u/wictorgummesson) ,

Unfortunately, there isn’t an easy way to grab the sheet names from an Excel file in Venus. Typically, you would use fixed values for this such as Sheet1 as you mentioned.

Usually, we recommend using a text-based file instead for an input, as this eliminates the risk of a sheet being improperly named. This being said, xlsx files work just fine.

---

## [Reply #10] Wictor  (@WictorGummesson)
*Posted: 2025-02-03T14:13:45.853Z*

Good to know!

Thank you for clarifying.

---
