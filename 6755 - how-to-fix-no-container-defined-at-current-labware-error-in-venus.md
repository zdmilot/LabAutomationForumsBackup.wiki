# How to fix "no container defined at current labware" error in venus?

- **Topic URL:** https://labautomation.io/t/how-to-fix-no-container-defined-at-current-labware-error-in-venus/6755
- **Topic ID:** 6755
- **Total Posts:** 4

---

## [Question #1] Rick Wierenga (@rickwierenga)
*Posted: 2025-10-22T04:01:39.270Z*

I get this when I use the “1000 ul core gripper transport” step

I am trying to move one plate from position a to position b on the same carrier. I have two plate definitions for this. I specify my plate in the “get labware from sequence” and “place labware at sequence” parameters of the step

thanks

---

## [Reply #2] Anatoly Myaskovsky (@thetoly)
*Posted: 2025-10-22T13:46:14.410Z*

Can you for the sake of the move, have two plates be the same definition and any further steps come from a different definition than the one used for the place sequence (have two plates with different definitions in the place location in the carrier, or create a place plate/sequence prior to placing it)?

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-10-22T13:54:05.054Z*

Hi Rick,

Please check that the labware definition for the rack has a container associated with it and the path is correct for the container.

If that all looks good and you’re still getting the error, then please provide a pkg of the method and a trace with the error.

[Link](https://download.hamiltonsupport.com/wl/?id=ztUaBHqQBnYresCYx5l1CG5rosE3ToFQ) to upload files  
Password: Hamilton2025

Thank you!

Eric

---

## [Reply #4] Rick Wierenga (@rickwierenga)
*Posted: 2025-10-24T20:37:00.373Z*

using a different plate definition solved it, thanks!

---
