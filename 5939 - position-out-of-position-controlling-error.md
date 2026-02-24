# Position out of Position Controlling Error

- **Topic URL:** https://labautomation.io/t/position-out-of-position-controlling-error/5939
- **Topic ID:** 5939
- **Total Posts:** 5

---

## [Question #1] Michael Davila (@Mike_SD)
*Posted: 2025-04-25T19:38:03.279Z*

Hello All,

Has anyone encountered an error like the one below? This has occurred on multiple STAR instruments, so not sure if this is method related or something going on with the hardware. The gantry will move to pick up tips using the 1000ul channels when a loud crashing noise occurs then this error message pops up.

[![Starburst error](images/5939_001_d8f225ea5e3042e35b49d3eea33435c485f5dd4d_2_609x499.jpeg)

Starburst error965×792 67.7 KB](images/5939_001_d8f225ea5e3042e35b49d3eea33435c485f5dd4d_2_609x499.jpeg "Starburst error")

Thanks!  
Mike

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-04-29T13:43:39.045Z*

Hi [@Mike\_SD](/u/mike_sd),

This error occurs when the expected position of the pipetting arm doesn’t match with the actual position of the arm. Based on the error and the crashing noise, this sounds to me like a hardware error and will likely require a service engineer to take a look at. That said, a couple items to consider:

1. Are the STARs experiencing the error running the same method? If so, does the error occur at the same step in each method?
2. Are firmware commands being used during any methods run on these instruments?
3. Have you identified what exactly is causing the crashing noise?

Thank you,  
Dan

---

## [Reply #3] Michael Davila (@Mike_SD)
*Posted: 2025-04-29T21:56:02.194Z*

Hi [@DanHartman\_Hamilton](/u/danhartman_hamilton),

Thanks for your reply with things to consider. Refer to my responses underlined below:

1. Are the STARs experiencing the error running the same method? If so, does the error occur at the same step in each method?  
   *Yes, both STARs are running the same method and It happens at random spots of the method, however all occurring during 1000ul channel tip pickup commands. The gantry has made a sudden stop where this “crashing” noise occurs, however it does not always produce the “Position out of position controlling error”*
2. Are firmware commands being used during any methods run on these instruments?  
   *Not sure, pipetting commands are controlled by a Hamilton library “Pipetting\_Controller v0.1”, not sure if there are any firmware commands within that library.*
3. Have you identified what exactly is causing the crashing noise?  
   *No, the method contains a plate stacker count verification where the gantry uses teaching needles to confirm the correct number of plates are stacked. The gantry moves from one side to the other without any issues, this appears to only occur during 1000ul channel tip pickup.*

Thanks,  
Mike

---

## [Reply #4] Connor Mochi (@connormochi)
*Posted: 2025-04-30T13:27:43.652Z*

Hello!

I also just started getting this error yesterday and posted about it [here](https://labautomation.io/t/venus-errorhandling-on-hardware-errors/4785/5). No crashing sound for me, just errors out when reusing the same tips to aliquot reagent multiple times. Might be the position of the tip plunger or something like that. The error disappeared after switching to pLLD.

-Connor

---

## [Reply #5] MF_Lento (@MF_Lento)
*Posted: 2025-10-10T22:35:36.099Z*

Check the X-arm secondary belt, pulley and gear for loose screws. Just like they said “expected position of the pipetting arm doesn’t match with the actual position of the arm”. The crashing noise might be the gear slipping or the belt. Had the same issue

---
