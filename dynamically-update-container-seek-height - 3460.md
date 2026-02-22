# Dynamically Update Container Seek Height

- **Topic URL:** https://labautomation.io/t/dynamically-update-container-seek-height/3460
- **Topic ID:** 3460
- **Total Posts:** 6

---

## [Question #1] Arielle DeMarco (@ArielleDeMarco)
*Posted: 2024-04-17T16:58:32.975Z*

Hi all!

[@BrandonBare\_Hamilton](/u/brandonbare_hamilton), is there a nifty way to set properties at the container level? Similar to “ADJUST\_SetProperties” of the Labware\_Property\_Query.smt…but if I’m not mistaking, I think all the property keys listed in the Labware Definition Keys.xlsx are at the rack level?

Specifically, looking to adjust the Seek Height of a container on the fly as the liquid level drops.

Thanks!

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-04-18T20:10:22.939Z*

Hi Arielle,

I’m certainly no [@BrandonBare\_Hamilton](/u/brandonbare_hamilton), but have you tried to enable this function via the System Configuration Editor to do what you’re trying to achieve?

[![image](images/3460_001_51960c5db480ed4df8e057f4e4fe1d3d444fc199.png)

image801×851 12.9 KB](images/3460_001_51960c5db480ed4df8e057f4e4fe1d3d444fc199.png "image")

Let us know if this helps!

-Eric

---

## [Reply #3] Arielle DeMarco (@ArielleDeMarco)
*Posted: 2024-04-19T17:17:03.576Z*

Ah ha, great point! In all my years, I have actually never used this.

Sidebar, requires sample tracking to be enabled and labware height >40mm. If we meet these requirements for this application, I will definitely give it a go!

Thanks for the great suggestion, Eric!

---

## [Reply #4] colin wehrhan (@cwehrhan)
*Posted: 2024-04-19T17:32:57.605Z*

There’s tabs on the labware properties .xls for containers, rack, and tml

---

## [Reply #5] aannccllyy (@aannccllyy)
*Posted: 2025-12-05T23:15:05.283Z*

![](images/3460_001_48.png) ArielleDeMarco:

> Labware Definition Keys.xlsx

Hi, where can I access the Labware Definition Keys.xlsx?

---

## [Reply #6] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-12-08T14:44:48.807Z*

Hi [@aannccllyy](/u/aannccllyy) ,

This file is imported with Labware Property Query as a dependency:

[![image](images/3460_001_644b2e8375d94be67819784886751a56795b9982.png)

image671×342 15.3 KB](images/3460_001_644b2e8375d94be67819784886751a56795b9982.png "image")

---
