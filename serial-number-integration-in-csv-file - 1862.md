# Serial Number integration in csv file

- **Topic URL:** https://labautomation.io/t/serial-number-integration-in-csv-file/1862
- **Topic ID:** 1862
- **Total Posts:** 3

---

## [Question #1] Chrisal (@chrism)
*Posted: 2023-07-19T14:53:23.371Z*

Each hamilton STAR has a four digit equipment/serial number. If I want to use the same script in different hamiltons, is there a function to integrate the serial number of any hamilton when creating a csv file on VENUS for the data files that are released?

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-07-19T16:47:39.448Z*

You can use the following library to retrieve the SN for a STAR, where the returned string can then be incorporated into the name of the files you are generating.

[HSLGetSerialNumber - STAR](https://download.hamiltonsupport.com/wl/?id=SbQzr5jCBAOH7bMSpo98TbTZAeZ07VBY)

Hope this helps.

-Nick

---

## [Reply #3] Pascal Houtzager (@Pascal)
*Posted: 2024-07-09T12:37:21.943Z*

[![image](images/1862_001_911369f13c247c109e1db3ee94988eb8c0c963ea.png)

image695×352 22.3 KB](images/1862_001_911369f13c247c109e1db3ee94988eb8c0c963ea.png "image")

The beauty of working with Venus, there are at least a hunderd ways to get what you want. Hope mine helped you too.

---
