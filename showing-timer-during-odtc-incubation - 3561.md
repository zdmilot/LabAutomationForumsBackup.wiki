# Showing timer during ODTC incubation

- **Topic URL:** https://labautomation.io/t/showing-timer-during-odtc-incubation/3561
- **Topic ID:** 3561
- **Total Posts:** 5

---

## [Question #1] JGolde (@JGolde)
*Posted: 2024-05-02T19:15:17.523Z*

HI there, I would like to have a timer pop up showing the amount of time left during an ODTC incubation. I am tracing that information out in the trc file, I cannot figure out how to get a timer window to appear during that incubation. Has anyone done this and can help out.

Thanks

---

## [Reply #2] Bradley Bare (@BirdBare)
*Posted: 2024-05-02T22:01:08.667Z*

I would start a timer at the same time. You can then use the ForkAndJoin library to show the non-stoppable timer display.

---

## [Reply #3] Brad  M. (@Brad)
*Posted: 2024-05-02T22:53:55.110Z*

How about using StepTracker to display the countdown timer? It’ll automatically be a parallel process to the ODTC method and you can pad the duration time for door open/close (10 seconds each) and use prior runs to determine the duration time of the ODTC method.

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) is there an updated version of StepTracker (or similar)?

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-05-03T01:23:36.518Z*

Yes, it’s been posted to the Libraries folder - see [this link](https://download.hamiltonsupport.com/wl/?id=3Ukm78cQ3LmCc71JGvHXnvnsVQAbBi4R)!

---

## [Reply #5] Brad  M. (@Brad)
*Posted: 2024-05-03T02:49:56.146Z*

Thank you!

---
