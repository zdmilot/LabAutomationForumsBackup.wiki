# Export All Labware/Carrier Positions for Method

- **Topic URL:** https://labautomation.io/t/export-all-labware-carrier-positions-for-method/6579
- **Topic ID:** 6579
- **Total Posts:** 4

---

## [Question #1] partyparrot (@partyparrot)
*Posted: 2025-09-15T15:38:17.691Z*

Is there a way in VENUS to export all the X, Y and Z coordinates for all the labware and carriers used in a specific method?

Thanks!

---

## [Reply #2] Ben (@bp11)
*Posted: 2025-09-15T15:49:17.345Z*

Check out this response from [@AlvaroCuevas\_Hamilton](/u/alvarocuevas_hamilton): [Get labware names, files, xyz coordinates from deck layout file - #14 by AlvaroCuevas\_Hamilton](https://labautomation.io/t/get-labware-names-files-xyz-coordinates-from-deck-layout-file/1348/14)

Couple this library with the LabwareAccess library and you should be able to build a .smt to export all of the information from the deck that you want

---

## [Reply #3] Xianghua (@Xianghua)
*Posted: 2025-09-17T19:12:22.203Z*

I had developed a tool, which can be easily used to read the deck layout file (.lay) and save the data into a markdown format file.

The program is open-source under the MIT license. [GitHub - VerisFlow/LayParser](https://github.com/VerisFlow/LayParser)  
Currently, the program does not read Z coordinates, but I believe it is easy to include it.

[![image](images/6579_001_10240b4ff95d33af3f9169366618c8ca6933e79e.png)

image1303×445 19.4 KB](images/6579_001_10240b4ff95d33af3f9169366618c8ca6933e79e.png "image")

[![image](images/6579_002_9aa3ec5c15d5de484cca8e59be331fee76435631.png)

image1121×744 56.2 KB](images/6579_002_9aa3ec5c15d5de484cca8e59be331fee76435631.png "image")

---

## [Reply #4] Kalpesh Gupta (@Kalpesh)
*Posted: 2025-09-17T20:18:40.880Z*

ALso Hamilton have a way where u can convert the layfile in ASCII and it have all the details.and all information u r looking for

---
