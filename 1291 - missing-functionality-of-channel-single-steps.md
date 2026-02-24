# Missing Functionality of Channel Single Steps

- **Topic URL:** https://labautomation.io/t/missing-functionality-of-channel-single-steps/1291
- **Topic ID:** 1291
- **Total Posts:** 7

---

## [Question #1] Don (@Donjohnson121)
*Posted: 2023-03-27T19:07:50.149Z*

Hi!

So in Venus I’m attempting to do an aspiration and dispense using the 8 channels, but the only options available are smart step aspiration and dispense with the only single step being a “on the fly” dispense.

How do I get single step aspiration and dispense to show up in my toolbox?

---

## [Reply #2] Ben (@bp11)
*Posted: 2023-03-27T19:24:33.380Z*

Open Hamilton Method Editor and select Tools > System Configuration Editor > Step Selection

The default install has quite a few useful single step commands hidden, so I suggest going through the entire list and enabling functions that are useful to your hardware config

---

## [Reply #3] Don (@Donjohnson121)
*Posted: 2023-03-27T20:15:36.995Z*

Thanks! I did this to get error handling to become visible, but I don’t see any for single steps

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-03-27T20:49:50.463Z*

There are two different step selection menus in system configuration editor. The tab/menu you used to enable custom error handling is the menu for general steps.

![image](images/1291_001_38385b4c3bed2f0c08a145d26cc48137e2c50c9c.png)

To toggle the ML\_STAR single steps you want visible, go to the ML\_STAR section in system config editor, and toggle the commands you want available in the single steps subsection, within the ML\_STAR category. I usually just double click the subsection header to enable all steps visible in one action, and then deselect any individual ones not desired to be visible in method editor. You don’t need to worry about deselecting steps for hardware components not enabled in the ‘Simulator Configuration’ subsection (components not relevant to your system) as VENUS will automatically hide these even if they are marked as ‘Step Visible’.

[![image](images/1291_002_f660d6a827a09ff5b63cdaf9f9861383ba0dbc55.png)

image930×811 48.6 KB](images/1291_002_f660d6a827a09ff5b63cdaf9f9861383ba0dbc55.png "image")

-Nick

---

## [Reply #5] Nat (@Nat)
*Posted: 2024-01-17T22:23:48.785Z*

This is an old post but it’s relevant to the question I have now. How does one add the single steps to sub-method libraries? I’m trying to build a library that involves the single steps but it is not appearing on my toolbox despite the steps being visible in the step selection. I’ve seen other libraries that have the single steps but failed to recreate how they did it.

---

## [Reply #6] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-17T22:27:15.515Z*

You need to add the ML\_STAR to the submethod to get access to the ML\_STAR commands.

[![image](images/1291_001_d8ae6287f6ed4a36b913ddc89c3d43d666355925.png)

image827×393 4.65 KB](images/1291_001_d8ae6287f6ed4a36b913ddc89c3d43d666355925.png "image")

Regular methods don’t need this as they are linked to a system deck layout which is how they get the ML\_STAR commands. Submethod libraries don’t have layouts so you need to tell it what instrument it is.

---

## [Reply #7] Nat (@Nat)
*Posted: 2024-01-17T23:15:57.952Z*

Thank you Eric!

---
