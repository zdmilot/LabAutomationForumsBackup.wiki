# iSwap Read Plate Barcode error

- **Topic URL:** https://labautomation.io/t/iswap-read-plate-barcode-error/5080
- **Topic ID:** 5080
- **Total Posts:** 5

---

## [Question #1] Lost_in_Automation (@Lost_in_Automation)
*Posted: 2024-11-14T18:22:54.916Z*

Hi All,

I am running VoV on Venus 6 and ran into an issue, while trying to execute the command iSwap Read Plate barcode I received the following error:

C0: Unknown firmware command, the required firmware module is not installed or activated.  
![image](images/5080_001_a8da8c7b83324b1d6932985af5db397ad88ad488.png)

Is this a command that can be performed on the Vantage instrument or do I have to come up with another work around to read this particular barcode of interest?

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-11-14T18:33:41.429Z*

Hi [@Lost\_in\_Automation](/u/lost_in_automation) ,

Unfortunately, this functionality is not supported by the default commands. We do have an alternative option to perform this step using the [IDL Tools Library](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FVantage%20IDL%20Tools%20Demo%20230215.pkg&mode=grid&download=1).

If your IDL is yellow, place this command at the beginning of the method with the value set to 1, otherwise set it to 0.  

[![image](images/5080_001_b0cf7502e41b7570bafaffc6eb54ce2e89bd663d.png)

image851×387 11.3 KB](images/5080_001_b0cf7502e41b7570bafaffc6eb54ce2e89bd663d.png "image")

For the IPG you can use the function **IPG\_PresentAndScan**.  

[![image](images/5080_002_d3dc01cad5baa1881bffcc5923059cbaa1bfe94d.png)

image742×537 23.3 KB](images/5080_002_d3dc01cad5baa1881bffcc5923059cbaa1bfe94d.png "image")

For the QCG you can use the function **QCG\_PresentAndScan**.  

[![image](images/5080_003_7e92d567df57eee6516eaa281bf98e2941676b88.png)

image746×532 23.5 KB](images/5080_003_7e92d567df57eee6516eaa281bf98e2941676b88.png "image")

---

## [Reply #3] Lost_in_Automation (@Lost_in_Automation)
*Posted: 2024-11-14T19:31:10.675Z*

Thank you [@BrandonBare\_Hamilton](/u/brandonbare_hamilton). I downloaded the IDL file and imported it to the instrument computers but I now have an HSL error with the IDL file. It looks like it is missing 2 sub methods:

[![image](images/5080_001_07c6789e04483751e43d6d3ead0e846092115202_2_380x500.png)

image917×1204 99 KB](images/5080_001_07c6789e04483751e43d6d3ead0e846092115202_2_380x500.png "image")

Did I do something wrong importing this .pkg file?

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-11-14T19:55:40.741Z*

Hi [@Lost\_in\_Automation](/u/lost_in_automation) ,

It looks like you have an older version of **Labware Property Query** on the computer that do not have the functions listed. Try deleting the folder **C:\Program Files (x86)\HAMILTON\Library\Labware Properties** and then import the IDL Tools library again using recovery and select no to all for the overwrite option. This should recreate the library with the missing functions added.

---

## [Reply #5] Lost_in_Automation (@Lost_in_Automation)
*Posted: 2024-11-14T20:59:40.048Z*

That was my issue! Thank you again [@BrandonBare\_Hamilton](/u/brandonbare_hamilton)

---
