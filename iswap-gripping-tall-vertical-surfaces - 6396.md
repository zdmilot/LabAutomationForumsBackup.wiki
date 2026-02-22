# iSWAP gripping tall vertical surfaces

- **Topic URL:** https://labautomation.io/t/iswap-gripping-tall-vertical-surfaces/6396
- **Topic ID:** 6396
- **Total Posts:** 7

---

## [Question #1] Ben (@ben)
*Posted: 2025-08-06T22:21:40.786Z*

I notice while gripping tall vertical surfaces, the two smooth metal sides of the iSWAP hand contact my plate more narrowly than the metallic fingers themselves. the plate rotates in the iSWAP grip & cause crashes

in this application, I require to grip the middle of the plate rather than the top of the plate, as the plate is going into an external hotel location with limited Z axis clearance (vspin centrifuge). so the metal sides of the iSWAP leading up to the gripper itself need to be below the top of the plate to fit in my centrifuge

has anyone troubleshooted these tricky constrained gripping scenarios?

grip & plate in question:

[![Screenshot from 2025-08-06 15-19-40](images/6396_001_30316042d961ac305aef10406452cc49ad9117a5_2_373x500.jpeg)

Screenshot from 2025-08-06 15-19-401053×1409 49 KB](images/6396_001_30316042d961ac305aef10406452cc49ad9117a5_2_373x500.jpeg "Screenshot from 2025-08-06 15-19-40")

if I can replace these gripper sharp-points with ones that are 1-2mm longer, it seems all my problems are solved. is this the best solution?

---

## [Reply #2] colin wehrhan (@cwehrhan)
*Posted: 2025-08-06T23:34:59.011Z*

I think Hamilton has a few different grippers I could be wrong. Have you emailed your sales rep? I may be misremembering since I was working on custom integrations, not sure if the dif grips are standard parts for sale

you could possible use core grippers as well?

---

## [Reply #3] bowlineknot (@bowlineknot)
*Posted: 2025-08-07T18:22:42.810Z*

If you replace the gripper pins you’ll have to open your gripper wider to clear your labware before gripping. Not sure if you have tight labware access restrictions.

You could try optimizing grip force and see how much it squeezes your plate, and how secure it is when moving the labware.  

[![image](images/6396_001_97c1965ffaf0eaf47aa40e5bb25328c9f6ce6bfe.png)

image260×333 6.61 KB](images/6396_001_97c1965ffaf0eaf47aa40e5bb25328c9f6ce6bfe.png "image")

It might be what you have is the best settings already though without changing the hardware.

---

## [Reply #4] Ben (@ben)
*Posted: 2025-08-07T22:29:47.103Z*

looks like the gripper ends are easily removable - i’ll CNC a few different versions & report back the best solution  

[![IMG_0500](images/6396_001_e8e4bd189fbf473d2d7403907960efb7bac3248c_2_666x500.jpeg)

IMG\_05004032×3024 384 KB](images/6396_001_e8e4bd189fbf473d2d7403907960efb7bac3248c_2_666x500.jpeg "IMG_0500")

---

## [Reply #5] Ben (@ben)
*Posted: 2025-08-08T05:02:28.895Z*

I figured out how to resolve this problem with a simple mechanical adjustment of 8 screws & wrote a tutorial [here](https://docs.pylabrobot.org/user_guide/00_liquid-handling/hamilton-star/hardware/adjusting-iswap-gripper-parrallelity.html)  

[![before-after](images/6396_001_3945eacc9d68aac159cde3accf385e15b577337d_2_690x421.jpeg)

before-after1833×1121 93.8 KB](images/6396_001_3945eacc9d68aac159cde3accf385e15b577337d_2_690x421.jpeg "before-after")

---

## [Reply #6] Mykle (@NuggetScientific)
*Posted: 2025-08-10T20:13:10.243Z*

Make sure the points on the pins are sharp.  
Sharp points = less grip strength needed to bite into a plastic plate

---

## [Reply #7] Mykle (@NuggetScientific)
*Posted: 2025-08-10T20:14:02.853Z*

Also label them as custom. If you get hit by a bus, the next guy would never be able to tell its custom and will bang their head on a table assuming its standard. ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=14 ":slight_smile:")

---
