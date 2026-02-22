# Liquid Class Data Base Error (STAR Venus 4)

- **Topic URL:** https://labautomation.io/t/liquid-class-data-base-error-star-venus-4/4367
- **Topic ID:** 4367
- **Total Posts:** 7

---

## [Question #1] Devin (@djunk)
*Posted: 2024-08-19T17:28:28.430Z*

Hi,

We have the following error on one of our STARs when accessing aspirate steps in the Venus Method editor. Opening the advanced section of a dispense step (where liquid classes are also visible) crashes Venus. This is clearly liquid class database related but we have not touched the database directly on this STAR recently. Power cycling and deleting + copying in new data base do not fix the issue. Even stranger, we can still run methods without errors, so this issue is only blocking method development.

[![image](images/4367_001_62ec9e7e4bb01dee1238f22007eeeb0e19d350b0.jpeg)

image720×540 28.1 KB](images/4367_001_62ec9e7e4bb01dee1238f22007eeeb0e19d350b0.jpeg "image")

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-08-19T17:53:33.784Z*

Hi [@djunk](/u/djunk)

Originally I was going to suggest running a VENUS software repair as to me this reads as a corrupted software component, but the formatting of the error description window suggests you may be running Windows 11.

Only VENUS 6 is validated to be compatible with Win11, and running VENUS 4 on a Win11 environment can result in issues of this nature.

Can you confirm which operating system you are using?

Thanks.

-Nick

---

## [Reply #3] Devin (@djunk)
*Posted: 2024-08-19T18:22:58.199Z*

Hi Nick,

We are indeed running Windows 11 Pro. We also have other STARs on windows 11 pro (all running Venus 4). Moving all these STARs to 10 would be quite disruptive. Is there another way to address this error?

thanks for the fast reply

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-08-19T18:42:30.095Z*

Hi [@djunk](/u/djunk) ,

Unfortunately, you are limited to either downgrading the OS to Windows 10 or upgrading VENUS to 6.

You are experiencing issues because VENUS is running within an OS it was not validated for.

---

## [Reply #5] Devin (@djunk)
*Posted: 2024-08-20T00:42:07.437Z*

Devastating but thank you guys for the information and fast replies. I hope others do not end up in this situation.

---

## [Reply #6] colin wehrhan (@cwehrhan)
*Posted: 2025-09-08T21:57:51.775Z*

[@BrandonBare\_Hamilton](/u/brandonbare_hamilton) is this still the case?

---

## [Reply #7] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-09-08T22:11:00.082Z*

[@cwehrhan](/u/cwehrhan) yes. Venus 6 and above is the only version of Venus that is compatible/validated with Windows 11.

---
