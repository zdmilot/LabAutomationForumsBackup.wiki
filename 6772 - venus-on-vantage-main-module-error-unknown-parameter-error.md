# VENUS on Vantage: Main module error / Unknown parameter error

- **Topic URL:** https://labautomation.io/t/venus-on-vantage-main-module-error-unknown-parameter-error/6772
- **Topic ID:** 6772
- **Total Posts:** 5

---

## [Question #1] Robert Kaptur (@rkaptur)
*Posted: 2025-10-24T16:42:48.156Z*

Hi everyone,

I’m trying to run **VENUS** on **Vantage**, but I keep running into this error.  
Has anyone else encountered this issue or know what might be causing it?

```
2025-10-24 09:31:24> SYSTEM : Analyze method - start; Method file C:\Program Files (x86)\HAMILTON\Methods\3_Move_Head.hsl  
2025-10-24 09:31:25> Microlab® Star with Venus on Vantage : Communication - progress; Connection to instrument is created.  
2025-10-24 09:31:25> Microlab® Star with Venus on Vantage : Main - error; An error occurred while running Vector. The error description is: Unknown parameter error. Firmware component Main module (0x29 - 0x1 - 0xa)  
2025-10-24 09:31:25> SYSTEM : Analyze method - complete with error;
```

---

## [Reply #2] labrat (@labrat)
*Posted: 2025-10-24T23:30:12.369Z*

Are you getting this error on every method or is it just throwing an error on this method?

---

## [Reply #3] Robert Kaptur (@rkaptur)
*Posted: 2025-10-25T07:56:21.824Z*

It happens with every method that I try to run through VENUS. I was able to operate the robot using INSTINCT but I would like to run pyhamilton eventually which is why I wanted to get VENUS working first.

---

## [Reply #4] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-10-27T18:04:28.625Z*

Hi [@rkaptur](/u/rkaptur),

INSTINCT V requires the HamiltonXRP service to be running in the background in order to operate properly, however, this service also blocks VENUS on VANTAGE (VoV) from working correctly, leading to the error you’re experiencing. In order to use VoV, you need to Stop the HamiltonXRP Service:

[![{EE4A464B-0CA0-4C76-A11C-E877BDB49D2D}](images/6772_001_1655c141271fcbcc9385fa988f2744af3bf933af.png)

{EE4A464B-0CA0-4C76-A11C-E877BDB49D2D}581×120 8.98 KB](images/6772_001_1655c141271fcbcc9385fa988f2744af3bf933af.png "{EE4A464B-0CA0-4C76-A11C-E877BDB49D2D}")

If you plan to work primarily in VoV at any point, then I suggest setting the HamiltonXRP Service ‘Startup type’ to Manual, so that it only starts when opening INSTINCT V (note, you will need to Stop the service again when switching back to VoV):

[![{3736D8E7-850D-4F4B-9AA2-4AB3497CEA20}](images/6772_002_ef530180274b0cd7180230ad41d7b12d046b558f.png)

{3736D8E7-850D-4F4B-9AA2-4AB3497CEA20}400×161 5.23 KB](images/6772_002_ef530180274b0cd7180230ad41d7b12d046b558f.png "{3736D8E7-850D-4F4B-9AA2-4AB3497CEA20}")

The above images are from the Services section of Task Manager.

Thank you,  
Dan

---

## [Reply #5] Robert Kaptur (@rkaptur)
*Posted: 2025-10-30T18:52:30.060Z*

This worked for me! Thank you [@DanHartman\_Hamilton](/u/danhartman_hamilton)

---
