# Error 1316 not a member function

- **Topic URL:** https://labautomation.io/t/error-1316-not-a-member-function/5854
- **Topic ID:** 5854
- **Total Posts:** 3

---

## [Question #1] Amanda (@anguye09)
*Posted: 2025-04-09T22:07:15.503Z*

Hi,

I kept getting this error and I’m very close to deploy the robot\_method.py successfully. Does anyone have any idea how to fix this?  

[![image](images/5854_001_4ec9960754612a0ba3b7b540c3b5280032cf50c0.png)

image1235×424 14.8 KB](images/5854_001_4ec9960754612a0ba3b7b540c3b5280032cf50c0.png "image")

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-04-17T15:10:41.038Z*

Hi [@anguye09](/u/anguye09),

The error you’re receiving here occurs when an instrument/device command exists inside a Method, but the corresponding instrument/device no longer exists in the matched Deck Layout. This most commonly occurs with peripheral devices which require addition to the Deck Layout in order to enable their library functions in the Method. That said, I forced this issue in my image below by deleting the ML\_STAR from my Deck Layout while my Method already had an Initialize command added:

[![{FE1B1095-6784-4FA1-8414-20DED8805654}](images/5854_001_eca4da83c8d8249487a46e912da0ea4f9fa4f78f.png)

{FE1B1095-6784-4FA1-8414-20DED8805654}835×234 14.3 KB](images/5854_001_eca4da83c8d8249487a46e912da0ea4f9fa4f78f.png "{FE1B1095-6784-4FA1-8414-20DED8805654}")

In your case, based on the most common occurrence of this error and the name of your method, it looks like there is one or more rogue “HxFan” steps in your Method/Sub-Methods. The “HxFan” library is used for the HEPA Hood and requires the “HxFan” device be added to the Deck Layout in order to enable those library functions. If your “HxFan” was deleted from the Deck Layout, or a new Deck Layout with no “HxFan” was attached to the Method, then this error occurs. To fix this, either add the “HxFan” device to the matching Deck Layout, or use the Analyzer windows ‘To Do List’ tab in Method Editor to track down the “HxFan” steps and delete them.

Thank you,  
Dan

---

## [Reply #3] Stefan Golas (@Stefan)
*Posted: 2025-04-17T16:57:33.097Z*

Thanks!

---
