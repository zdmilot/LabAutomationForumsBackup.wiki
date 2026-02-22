# Solution for in deck storage of HV 1000 uL tips

- **Topic URL:** https://labautomation.io/t/solution-for-in-deck-storage-of-hv-1000-ul-tips/6785
- **Topic ID:** 6785
- **Total Posts:** 8

---

## [Question #1] day (@day)
*Posted: 2025-10-27T14:13:06.713Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) [@BrandonBare\_Hamilton](/u/brandonbare_hamilton)

Good morning! Hope you can come to the rescue again:

We have a method that requires a great deal of HV tips (sterile/filtered) & 2d Matrix tube racks. We’re limited to using a preexisting setup using the STAR (the goal is to show proof of concept then upon success, this group can finally get their own).

At any rate, are there any nested or stackable 1000 uL tips by chance? Any solution to fit as many HV tips on a deck that doesn’t take up so much space would solve all of our problems. Hoping that’s plausible & appreciate your help either way.

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-10-27T14:19:27.658Z*

There aren’t any options for stacking 1mL tips except in tip boxes stacked in Entry/Exit modules on the VANTAGE platform.

---

## [Reply #3] day (@day)
*Posted: 2025-10-27T17:02:10.781Z*

I figured as much, but was hoping out of sheer luck if anything else existed. Thank you for the prompt help as always!

---

## [Reply #4] Kalpesh Gupta (@Kalpesh)
*Posted: 2025-10-30T01:36:14.988Z*

u can try to use 300ul tips and do 2-3 transfer. that may be a little slower but u can put too may tips or even changing 300ul tips. u can put 4 times more tips.

---

## [Reply #5] day (@day)
*Posted: 2025-10-30T13:51:45.747Z*

Appreciate the help, but unfortunately using 1000 uL tips is too low for our purpose as it is (ideally will eventually get 5 mL channels) but for now using 1 mL channels for HV transfers for at least 5 mL and up so it already takes a lot longer with that restriction. I’m afraid theyll run away from wanting to use Hamilton going even lower.

---

## [Reply #6] Jason DesRosiers (@JDesRo)
*Posted: 2025-10-30T16:48:02.243Z*

Looks like you might do better with a bulk dispenser of some type.

---

## [Reply #7] Patrick (@PatrickM)
*Posted: 2025-10-30T21:21:52.511Z*

I’ve got to be honest, high throughput with high volumes is extremely niche. Normally you’d want one or the other.  
I don’t know how much space you’ve got, but without any additional equipment etc. your best bet is a rolling semi-automatic approach, eg. unload empty tip carriers so they can be refilled while tips from another are being used. You could implement sending a mail once a carrier is ready to be filled (utility library), or start a notification executable, to inform a user that they can fill up tips. You could then continuously extend the tip sequence and have the system wait when no more positions are available.

---

## [Reply #8] day (@day)
*Posted: 2025-11-05T14:41:08.266Z*

Awesome feedback Patrick, thank you so much. I think we definitely will be doing that at least to start. Seems the only real feasible way, I love the notification idea, thank you for your brilliant ideas. Makes a world of difference.

---
