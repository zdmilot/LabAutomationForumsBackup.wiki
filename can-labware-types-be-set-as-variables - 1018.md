# Can labware types be set as variables?

- **Topic URL:** https://labautomation.io/t/can-labware-types-be-set-as-variables/1018
- **Topic ID:** 1018
- **Total Posts:** 9

---

## [Question #1] Amanda Emree (@Madclem1)
*Posted: 2023-02-01T18:07:19.804Z*

I want to be able to set a 96 well labware type, decided by a user at run time, within a Venus method. I am wondering if it is possible and/or how to do this.  
I realize that I can put multiple plate types overlayed on the deck and can use sub-methods but this is clunky and I was looking for a more elegant solution.

---

## [Reply #2] bowlineknot (@bowlineknot)
*Posted: 2023-02-01T18:58:12.852Z*

A possible solution is to have an array of sequences containing all possible labware, and then setting the index of the array of sequences for the following asp/dis commands. This would require having multiple plate types overlaid on the deck. Or you could generate the labware during run time with a library and create a sequence to use with that labware for your following asp/dis commands.

---

## [Reply #3] Stefan Golas (@Stefan)
*Posted: 2023-02-01T20:23:34.168Z*

This is really easy with variable assignment in PyHamilton

---

## [Reply #4] Kyle Cook - www.GeNovu.com (@KyleCook_GeNovu)
*Posted: 2023-02-02T01:09:04.820Z*

[![image](images/1018_001_918a0bef10f5bee7b6d205be0f80e86802857b9e.png)

image802×489 18.8 KB](images/1018_001_918a0bef10f5bee7b6d205be0f80e86802857b9e.png "image")

HSLDevLib and the AppsLibrary have this function. The config file is the definition file of the plate you want to add. So you’ll have an array of Plate Type aliases (e.g. ‘Costar Round Bottom’) then you can have a lookup table submethod that If Selected PlateType = XYZ, ConfigFile = “Fully qualified path\XYZ.rck”.

---

## [Reply #5] Kalpesh Gupta (@Kalpesh)
*Posted: 2023-02-02T01:34:59.161Z*

I use this function all the time. AS we load labware at run time. Let me know if you have any questions. Also u can pass those as variable for Excel file or drop down

---

## [Reply #6] Amanda Emree (@Madclem1)
*Posted: 2023-02-02T15:53:03.281Z*

This is great information. I’m excited to try it. Thanks you.

---

## [Reply #7] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-02-02T21:31:30.652Z*

To add to this discussion, I would like to introduce the HSLLabwrAccess library, which contains similar commands to the DevLib but also contains additional functionality. For example, it allows for selection of adding a Cover (lid) when adding Labware to the deck, or even increasing/reducing Stack sizes at runtime.

An installer for the LabwrAccess library can be downloaded at this link: [HSLLabwrAccess V204.zip :: Hamilton](https://download.hamiltonsupport.com/wl/?id=yHUKtYYqp9ULMqIZFm3pRKhdUyILcMGM)  
This installer will place a demo method in the “HAMILTON\Methods\Library Demo Methods\HSLLabwrAccess” folder for reference.

I uploaded a demo method specifically for this thread using the LabwrAccess library to this link: [Add Labware at Runtime.pkg :: Hamilton](https://download.hamiltonsupport.com/wl/?id=y7ZBKBv3ElJBQ3ocooBCLkLqw8ZysltH)

Thank you,  
Dan

---

## [Reply #8] Me (@luisvillaautomata)
*Posted: 2023-02-02T23:39:05.608Z*

Wow we get our own demo methods from the pro’s!

---

## [Reply #9] JF (@oldwhpsian)
*Posted: 2023-02-03T16:19:53.238Z*

Indeed. This forum really is an incredible place ![:100:](https://labautomation.io/images/emoji/twitter/100.png?v=12 ":100:")

---
