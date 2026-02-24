# Mixing on Hamilton Starlet Venus 6

- **Topic URL:** https://labautomation.io/t/mixing-on-hamilton-starlet-venus-6/5954
- **Topic ID:** 5954
- **Total Posts:** 6

---

## [Question #1] Amanda Emree (@Madclem1)
*Posted: 2025-04-29T19:21:40.260Z*

Is there a way to allow mxing beyond 60 cycles without moving the tips out of the liquid? I need to mix samples for 30 minutes wih out removing the tips from the lquid because it causes bubbles that result in sample loss. It appears that an error occurs over 60 cycles.

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-04-29T20:13:00.332Z*

Hi [@Madclem1](/u/madclem1),

There is a limitation on number of Mix Cycles set to 99, however the error you’re receiving is due to surpassing the maximum time any instrument single step is allowed to process, which is five minutes. This timeout is not adjustable; however, there is a function in the Pipetting Tools Library (part of the STAR Tools Suite which can be downloaded at this [link](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FSTAR%20Tools%20Demo%20240507.pkg&mode=grid&download=1)) called PIP\_MixFromFixedHeight.

[![{0DFA61D2-B878-462E-86AE-10F0E42D6316}](images/5954_001_934cf27049ebaa05ff671f517a80220fdaf5e226.png)

{0DFA61D2-B878-462E-86AE-10F0E42D6316}731×187 10.6 KB](images/5954_001_934cf27049ebaa05ff671f517a80220fdaf5e226.png "{0DFA61D2-B878-462E-86AE-10F0E42D6316}")

This function has the same Mix Cycle limitation as a standard step, but bypasses the five minute timeout and has a parameter for End Position, which allows multiple calls of this function while leaving the tip in liquid by preventing the tip from returning to the Traverse Height between function calls (use input 3 for Liquid Level).

![{B81EBADA-44EB-41B3-BA95-2B2BEC70781A}](images/5954_002_220713da1d7f6e61f88552178f5f357438d609b3.png)

Thank you,  
Dan

---

## [Reply #3] Amanda Emree (@Madclem1)
*Posted: 2025-04-29T20:18:43.094Z*

That’s great.I’ll try it out. Thank you.

---

## [Reply #4] Amanda Emree (@Madclem1)
*Posted: 2025-04-30T16:54:50.735Z*

Quick question, is this doable with the 96 head?

---

## [Reply #5] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-04-30T17:29:58.279Z*

Hi [@Madclem1](/u/madclem1),

Unfortunately, there isn’t a single command to handle this mix with the MPH96 in the same fashion as the channels, however, such a technique can be mimicked by using the ‘MPH\_AspirateFromFixedHeight’ and ‘MPH\_DispenseToFixedHeight’ in a loop with each having the same End Position. Each iteration of the Aspirate/Dispense can be considered a single ‘mix cycle’, and the tip won’t leave liquid due to the matching End Position of “Liquid Level”

Thank you,  
Dan

---

## [Reply #6] Amanda Emree (@Madclem1)
*Posted: 2025-04-30T18:10:57.399Z*

That’s what I thought. It’s what I was trying before I left yesterday. Thank you for confirming.

---
