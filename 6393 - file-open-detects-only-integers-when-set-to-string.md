# File:Open detects only integers when set to string

- **Topic URL:** https://labautomation.io/t/file-open-detects-only-integers-when-set-to-string/6393
- **Topic ID:** 6393
- **Total Posts:** 5

---

## [Question #1] Erik (@EH421)
*Posted: 2025-08-06T14:58:53.284Z*

I’m reading in a .csv with File:Open and the column SourceBarcode contains both strings and integers. I’ve set the File:Open to read this column in as a string but when I retrieve column specification for the .csv, it seems to not read in the “NA” string and only read the numerical values. Does anyone know why this happens?

Here is how my File:Open is set up. I updated this to use a comma delimiter after I notice it was set to a “;” but that didn’t seem to change anything.  

[![image](images/6393_001_dc1b9f2b10c1573bc36aca26ba2df30e162808a6.png)

image518×589 15.4 KB](images/6393_001_dc1b9f2b10c1573bc36aca26ba2df30e162808a6.png "image")

Here is retrieve column specifiation data  

[![image](images/6393_002_ca7e2700a6e8e1a5dabf5e34992b288cecf2f226.png)

image672×429 12.8 KB](images/6393_002_ca7e2700a6e8e1a5dabf5e34992b288cecf2f226.png "image")

Here is my .csv file that is being read in  

[![image](images/6393_003_e7c4de89744d1df0c57bede4583db749632bb2ab.png)

image765×242 7.34 KB](images/6393_003_e7c4de89744d1df0c57bede4583db749632bb2ab.png "image")

---

## [Reply #2] Erik (@EH421)
*Posted: 2025-08-06T15:28:47.784Z*

Additional information after more testing

I think this issue has to do with the number of “NA” strings before we reach the cells with serial numbers (int). Through the process of elimination I have found that having <= 12 “NA” prior to a serial number in the csv will result in the File:Open seeing the NA as blank or null, but if I have 13 “NA” prior to a serial number, then File:Open works as expected and reports both the “NA” and serial number in the retrieve column specification. Seems really odd.

12 NAs prior to serial numbers  

[![image](images/6393_001_577b948a6a9aff3fae533f426e8a1d0b19c6c354.png)

image669×432 12.6 KB](images/6393_001_577b948a6a9aff3fae533f426e8a1d0b19c6c354.png "image")

13NAs prior to serial numbers is able to read the NA strings.  

[![image](images/6393_002_df03336471fd7e8698a2f171bb5d4b6950d820a7.png)

image670×429 13 KB](images/6393_002_df03336471fd7e8698a2f171bb5d4b6950d820a7.png "image")

Edit:  
I compared the schema.ini files generated between the 12 NA and 13 NA and they are identical so I don’t suspect the schema.ini as the culprit.

---

## [Reply #3] colin wehrhan (@cwehrhan)
*Posted: 2025-08-06T17:09:08.279Z*

Hey,

I think it is related to this:

![](images/6393_001_3293_2.png)
[Issue with file parsing](https://labautomation.io/t/issue-with-file-parsing/3101/4) [Hamilton (Venus)](/c/hamilton-venus/7)

> This is a pretty old thread but the blanks when importing a mixed worklist is from Microsoft jet engine trying to guess the type of data in the file, by default it only looks at the first 8 rows I believe. This is turned on when you import mixed types.
> By changing the registry here:
> Computer\HKEY\_LOCAL\_MACHINE\SOFTWARE\WOW6432Node\Microsoft\Jet\4.0\Engines\Excel.
> Then setting:
> TypeGuessRow from 8 to 0
> This should allow you to import mixed types without blanks. Also FYI the Append Mode does …

Try append mode and see if it fixes it; then if you want change the registry and it should work in read mode as well.

---

## [Reply #4] Erik (@EH421)
*Posted: 2025-08-06T19:05:47.938Z*

Thank you, setting it to append did fix the issue, although I would prefer it not try to guess the type by default. I will look into changing the registry and if that is something I can implement in the future.

---

## [Reply #5] colin wehrhan (@cwehrhan)
*Posted: 2025-08-06T19:11:17.104Z*

I believe this is fixed in Venus6 as they are using a newer excel engine, could be wrong though, haven’t fully tested.

lol its a mind bending bug, wasted so much time on it many moons ago

---
