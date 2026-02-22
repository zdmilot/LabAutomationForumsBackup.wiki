# Sorting Sequences at Runtime

- **Topic URL:** https://labautomation.io/t/sorting-sequences-at-runtime/1995
- **Topic ID:** 1995
- **Total Posts:** 3

---

## [Question #1] Florian Werner (@Florian)
*Posted: 2023-08-14T13:56:55.149Z*

We are setting up a 384-well qPCR plate with several (up to 32) different Master Mixes. We have a method that works well and is reasonably fast (filling the Master Mixes one after vertically every other row), but results in a rather unsorted final layout - this makes evaluation after the PCR-run more cumbersome.  
An option would be to work horizontally for the mixes, but if then the samples are transferred per mix, this slows down the method.  
Is there a way to sort the sequences, ideally favoring speed for the sample transfer, so that samples for different master mixes in the same column are transferred simultaneously. Or are there algorithms to optimize this automatically from a worklist? I was hoping the sequence library would provide this, but it seems to not be the case.  
The ML Prep does something like this, but is based on Instinct, as far as I am aware.

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-08-14T15:12:11.349Z*

Hi [@Florian](/u/florian) ,

In terms of sorting sequences for fastest pipetting based on well position, I would suggest using the STAR Channel Tools sub-method library. There is a post [here](https://forums.pylabrobot.org/t/library-downloads-requests/40/82?u=danhartman_hamilton) that has a download link and some information on the sort functions and how they’re used. The function works by sorting sequences just before pipetting occurs, focusing on the next X transfers, where X is the number of channels input. It also takes into account channel access restrictions for systems with more than 8 channels.

Thank you,  
Dan

---

## [Reply #3] Florian Werner (@Florian)
*Posted: 2023-08-15T06:07:26.646Z*

Thank you Dan! This forum is amazing and the Hamilton support team is stellar!

---
