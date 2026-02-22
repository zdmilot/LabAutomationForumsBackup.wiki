# Disabling barcode reading

- **Topic URL:** https://labautomation.io/t/disabling-barcode-reading/5559
- **Topic ID:** 5559
- **Total Posts:** 4

---

## [Question #1] NFred (@NFred)
*Posted: 2025-02-14T08:55:55.859Z*

A back to basics question: I want to disable “Load Carrier” - step from reading any barcodes, how to achieve this? I tried adding a `MlStarNoReadBarcode` property to the tube carrier labware but that didn’t work. Also haven’t figured out if and how this is doable through the Load Carrier “Error Settings”?

Thanks!

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-02-14T14:18:17.593Z*

Hi [@NFred](/u/nfred) ,

If you change the **MlStarCarCountOfBCPos** property to 0, that will tell the Autoload there are no sites to scan. It will still verify the carrier barcode but should immediately load the carrier back into the system with no scanning.

[![image](images/5559_001_703fedce097328e4f5306893cd7aeeda30b17a60.png)

image860×405 38.8 KB](images/5559_001_703fedce097328e4f5306893cd7aeeda30b17a60.png "image")

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-02-14T14:25:07.958Z*

Another option is to disable barcode reading in the specific Load Carrier (Single Step). In the Advanced option, enter “” in the **Positions of labware items to be used** parameter field as shown below:

![image](images/5559_001_69d82d1a2971bd8f50ab0b3b8ae578984232574e.png)

In the Help section, it details what wildcards can be set in this field:

Wildcards:

| “?” | To read all positions where a labware is present, use the question mark character placed between quotation marks as a wildcard (used as default). |
| --- | --- |
| “\*” | To read all positions use the asterisks character placed between quotation marks as a wildcard |
| “1,2” | To read only defined positions use the number character placed between quotation marks as position, separated with comma. |
| “” | To read no barcodes use the empty string. |

---

## [Reply #4] NFred (@NFred)
*Posted: 2025-02-17T07:42:54.277Z*

Thanks guys for the help!

---
