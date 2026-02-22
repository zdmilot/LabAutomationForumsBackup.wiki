# SQL Command from variable worklist

- **Topic URL:** https://labautomation.io/t/sql-command-from-variable-worklist/2694
- **Topic ID:** 2694
- **Total Posts:** 7

---

## [Question #1] Dave (@DaveWigglesworth)
*Posted: 2024-01-05T11:06:14.984Z*

Hi,

I’m making a Normalisation method where the input worklist is selected and referenced to as “str\_worklist”. For optimisation of tips and time I don’t want to add any lines where the buffer volume to transfer is 0, however I’m struggling to workout the command string to enter since the table name is variable. Probably something simple I’ve overlooked!

[![Capture](images/2694_001_fbea989be80fce4cf004b81cf864bf4f9bf7f029.png)

Capture526×611 18.9 KB](images/2694_001_fbea989be80fce4cf004b81cf864bf4f9bf7f029.png "Capture")

Any help appreciated !!

---

## [Reply #2] Fernando (@FEPrecedeBio)
*Posted: 2024-01-05T13:19:32.201Z*

I think the source is missing. You may want to try “Select \* From str\_worklist where [Buffer Volume] > 0”.

---

## [Reply #3] Dave (@DaveWigglesworth)
*Posted: 2024-01-05T13:33:10.465Z*

Yes sorry, I didn’t add the source in the screenshot because I couldn’t make one that worked. I think because the str\_worklist is the entire path it causes it to fail, as the Source should be just the file name

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-05T14:43:15.319Z*

Could you please provide an example worklist file?

It can be uploaded to the shared folder [here](https://download.hamiltonsupport.com/wl/?id=ztUaBHqQBnYresCYx5l1CG5rosE3ToFQ).

Password is Hamilton23.

---

## [Reply #5] Dave (@DaveWigglesworth)
*Posted: 2024-01-05T15:04:58.692Z*

Hi Eric,

Thanks, I have uploaded one now. Important to note the file name will never be the same but the internal format will be

---

## [Reply #6] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-01-05T16:19:08.762Z*

Hi [@DaveWigglesworth](/u/davewigglesworth),

Thank you for uploading the example worklist. There are a couple things that need to be taken into account here to achieve your goal:

1. To have a variable table name in the Command String parameter, the Command String needs to be made in a variable of its own before the File: Open command is called
2. The table name for .csv files require the following format: [TableName#csv]. The period “.” in the file name and extension needs to be replaced with a hashtag “#”

One way to go about this is to use a combination of the HSLExtensions File library (installer can be downloaded [here](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FHSLExtensions.Setup_v1.1.0.zip&mode=grid)) and the HSLStrLib to setup the Command String. Refer to the image below.

1. Call “GetFileName” from the File library to return the file name and extension from the full file path: “ExampleWorklist1\_random.csv”
2. Call “StrReplace” from the HSLStrLib, pass in the return from “GetFileName”, “.”, and “#” to replace the period with a hashtag. The input variable is adjusted without an additional return: “ExampleWorklist1\_random#csv”
3. Call “StrConcat” from the HSLStrLib to build the Command String by concatenating the various pieces of the SQL Command along with the table name variable. In this case, input “SELECT \* FROM [”, table name variable, “] WHERE [Buffer Volume] > 0”. This will yield a Command String: “SELECT \* FROM [ExampleWorklist1\_random#csv] WHERE [Buffer Volume] > 0”
4. Call the Command String variable in the File: Open command. In this case, stored in “t\_strSQLCommand”

![image](images/2694_001_9989ccda0cb99eda86d60615a0e0889a6e63ccd1.png)

This technique can be used for different file types (Excel files sometimes require the dollar sign “$” at the end of the Sheet name) and for other variable clauses in the Command String.

Thank you,  
Dan

---

## [Reply #7] Dave (@DaveWigglesworth)
*Posted: 2024-01-07T21:10:07.923Z*

Hi Dan,

Thank you this makes a lot of sense! Thanks for the speedy help!

---
