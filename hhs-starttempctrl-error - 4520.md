# HHS StartTempCtrl Error

- **Topic URL:** https://labautomation.io/t/hhs-starttempctrl-error/4520
- **Topic ID:** 4520
- **Total Posts:** 3

---

## [Question #1] S (@Ham)
*Posted: 2024-09-09T19:00:06.046Z*

Hello,

I’m having an issue with a HHS library command, and I’m sure there is a quick fix for this that I’m not thinking of. As shown in the pictures below, I keep getting an error saying my HHS isn’t initialized despite having a submethod that initializing them. I initialized them using CreateUSBDevice as the error suggests using. I exported the HHS variables from the submethod, so I’m confused as to why I am getting this error with the StartTempCtrl command.

![HHSerror](images/4520_001_a429c47a0263406123b2713993d6dfd01884ea0d.png)

Thank you!

---

## [Reply #2] S (@Ham)
*Posted: 2024-09-09T20:49:24.762Z*

Would only let me add one image, here is the command  
![tempctrl](images/4520_001_0f1c6d3cc700c729bc7473cb5db89b052daea757.png)

---

## [Reply #3] bowlineknot (@bowlineknot)
*Posted: 2024-09-09T23:01:18.441Z*

oh, sounds like whichever variable you are using to initialize the HHS in the submethod isn’t being outputted.

Could be that you are using the same variable name and that could cause issues with your start temp ctrl command. Try doing your initialization step in the main method and see if that helps.

---
