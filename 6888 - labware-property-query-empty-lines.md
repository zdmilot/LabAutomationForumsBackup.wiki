# Labware Property Query - empty lines

- **Topic URL:** https://labautomation.io/t/labware-property-query-empty-lines/6888
- **Topic ID:** 6888
- **Total Posts:** 6

---

## [Question #1] Wictor  (@WictorGummesson)
*Posted: 2025-11-18T08:51:35.921Z*

Good morning!

I am trying to use the Labware Property Query from the Hamilton file download. I bump into some issues where the explanatory text is missing for some functions. For example, I am trying to use MoveLabwareToDeckSite of LPQ but the lines are empty. -Even harder to understand what to enter ![:wink:](https://labautomation.io/images/emoji/twitter/wink.png?v=14 ":wink:") .  

[![image](images/6888_001_a380dd4bf22cefe8ec4fa6430471f736920a1b31_2_690x359.png)

image1260×657 13 KB](images/6888_001_a380dd4bf22cefe8ec4fa6430471f736920a1b31_2_690x359.png "image")

Has anyone else had similar issues and maybe a fix for the problem? If there is work arounds or a similar function (or the same in another library) i would be happy to try that out also.

---

## [Reply #2] Sorro (@Sorro)
*Posted: 2025-11-18T09:43:43.315Z*

I agree that the description is missing, but when you scroll to the left you’ll see the column named “Name” and the given variable names should help to find the right inputs.  

[![image](images/6888_001_376bdb959f88c6115671afea13a90deb25886671.png)

image963×139 2.91 KB](images/6888_001_376bdb959f88c6115671afea13a90deb25886671.png "image")

---

## [Reply #3] Wictor  (@WictorGummesson)
*Posted: 2025-11-18T09:48:27.091Z*

Oh wow…

For anyone also encountering this issue: Just drag the window to be wider.

Thanks [@Sorro](/u/sorro)

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-11-18T15:08:52.735Z*

Hi [@WictorGummesson](/u/wictorgummesson) ,

Apologies for that. I’m going to have to talk with the author of the library to make sure descriptions are filled in for every function ![:wink:](https://labautomation.io/images/emoji/twitter/wink.png?v=14 ":wink:")

The first column gets truncated when the other columns are expanded too wide. I prevent this by making sure the Description and Value columns have a consistent width that is within the boundaries of the window to prevent the scroll bar from being needed.

[![image](images/6888_001_954373e2b54e68cd67b8d0e35dd3ea6f534f0678_2_690x288.png)

image1036×433 15.4 KB](images/6888_001_954373e2b54e68cd67b8d0e35dd3ea6f534f0678_2_690x288.png "image")

---

## [Reply #5] hoai nguyen (@chips-a-hoai)
*Posted: 2025-11-18T19:31:31.226Z*

it’s a bug where the column width is too large. if you scroll to the left, you should be able to see the missing “Name” column. your image is only showing “Description” and “Value”.

---

## [Reply #6] Wictor  (@WictorGummesson)
*Posted: 2025-11-19T07:16:31.355Z*

Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton),

Actually i think it was quite okay once i could see the “name” column. But before i knew that it was just truncated i was a bit lost ![:joy:](https://labautomation.io/images/emoji/twitter/joy.png?v=14 ":joy:").

For anyone that might google this later: there is a function in virtual labware 2 that queries template and site (getlabwaretemplateandposition).

Also: for anyone running early version of Venus 6, the movement is not updating in simulation but works whenever put onto the system.

---
