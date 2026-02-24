# cLLD vs. fixed height

- **Topic URL:** https://labautomation.io/t/clld-vs-fixed-height/7338
- **Topic ID:** 7338
- **Total Posts:** 6

---

## [Question #1] automation_viome (@automation_viome)
*Posted: 2026-02-19T21:06:06.380Z*

Hi all, I was wondering what your experience has been with volumes under 10 uL. Have you seen better results using cLLD or fixed height for aspirate, dispense, and mixing? Thank you!

---

## [Reply #2] Christina (@Christina)
*Posted: 2026-02-20T17:21:49.676Z*

For aspirate:  
Both cLLD and fixed height work well. For example, when pipetting less than 10ul out of a 1.5ml tube I usually just pipette near the bottom. When pipetting out of a 200ul well I more prefer cLLD. You have to test both in your assay to determine what works best CONSISTENTLY. The low volume pipette steps can be finicky.  
Also don’t use the 10ul tips, I don’t know why but they aren’t as accurate as the 50ul tips at low volumes and the cost is higher.

For dispense:  
If it’s an empty well I touch off the bottom then jet dispense at 0.5mm with liquid following on. I also changed the liquid class quite a lot to be able to do this and can share some tips if needed.  
If pipetting into a liquid it’s always cLLD. Low volumes often need a LC with a slightly larger blow out volume and this can cause bubbles at the bottom of the tube/well depending on the fixed height of the dispense. Most bubbles created with cLLD will float to the top and hopefully pop. If they don’t they usually don’t cause an issue with the next aspirate step out of that tube/well.

---

## [Reply #3] Evan (@evwolfson)
*Posted: 2026-02-20T17:50:46.679Z*

![](images/7338_001_4048_2.png) Christina:

> Also don’t use the 10ul tips, I don’t know why but they aren’t as accurate as the 50ul tips at low volumes and the cost is higher.

I’ve had this experience as well for 8-span. Just be sure to minimize submerge depth so carryover doesn’t affect the volume transfer at very low volumes. I’ve had success down to 1uL pretty easily.

To make it more complicated though - I do find the 10 uL tips to work well with the 96MPH. Not sure what the exact reasons are but it’s what I had to use to get my 384 qPCR setup working.

---

## [Reply #4] Christina (@Christina)
*Posted: 2026-02-20T18:10:53.376Z*

![](images/7338_001_228_2.png) evwolfson:

> To make it more complicated though - I do find the 10 uL tips to work well with the 96MPH.

Well that’s some top tier information right there. We have two full boxes of the 10ul tips and recently acquired a second Hamilton robot, a Starlet with a 96MPH. I’ll give them a try.

---

## [Reply #5] Evan (@evwolfson)
*Posted: 2026-02-20T18:20:45.441Z*

Let me know if you’d want a LC or example method! It’s pretty basic though, just good precision and some LC calibration offsets

---

## [Reply #6] Christina (@Christina)
*Posted: 2026-02-20T18:30:08.838Z*

Thanks so much, I’ll reach out when we start a project that would use them! Right now I’m focused on automating magnetic bead DNA extractions which comes with it’s own host problems to solve. I saw in a previous post today that you have quite a lot of experience with that also; if you don’t mind chatting I’d love to get your input on where the downfalls usually lay.

---
