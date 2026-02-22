# Venus 6 Smart Step Tip Loading

- **Topic URL:** https://labautomation.io/t/venus-6-smart-step-tip-loading/4146
- **Topic ID:** 4146
- **Total Posts:** 11

---

## [Question #1] Lost_in_Automation (@Lost_in_Automation)
*Posted: 2024-07-19T19:34:47.343Z*

Not sure if this is user error or something else.

I am trying to load a carrier of tips using the STAR Smart Step. I am putting the relevant information into the box that pops up (i.e. Sequence, Checking the box for the Tip Counter, and putting the appropriate tip counter). With the program written as is, I run the method and it gets to the tip sequence loading step and immediately aborts with the following message, VENUS execution ended abruptly. No other hints as to what has happened. Has anyone seen this type of error and how to fix it?

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-07-19T19:39:34.792Z*

Can you upload the trace file and method pkg so we can help troubleshoot further?

You can use [this link](https://download.hamiltonsupport.com/wl/?id=ztUaBHqQBnYresCYx5l1CG5rosE3ToFQ).

Password is Hamilton23

---

## [Reply #3] Lost_in_Automation (@Lost_in_Automation)
*Posted: 2024-07-21T23:15:44.725Z*

I uploaded the .pkg files and the .trc file for the issue I am having

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-07-22T16:08:14.851Z*

Hi [@Lost\_in\_Automation](/u/lost_in_automation) ,

This appears to be an interaction with 2D mode, the tip editor and our new Run Control.

I was only able to reproduce your issue by switching to 2D mode, however reverting back to 3D mode resulted in the steps performing as expected.

Verify that your **Deck View mode** is set to **3D** and not **2D.**

[![image](images/4146_001_e0630ae48a8273e7310f30394adfc8e04cf34a12_2_690x274.png)

image1687×671 185 KB](images/4146_001_e0630ae48a8273e7310f30394adfc8e04cf34a12_2_690x274.png "image")

We have let product management know of this issue.

---

## [Reply #5] Lost_in_Automation (@Lost_in_Automation)
*Posted: 2024-07-23T15:14:05.954Z*

Thank you [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) for looking into this. When I set the Deck View Mode to 3D and go into method editor I get the following error:  
![Venus Error](images/4146_001_a615127dbdcaecd4b27dd027601014c5dfe7e0d6.jpeg)

I have uninstalled and reinstalled Venus 6 and made sure all Windows updates are up to date.

---

## [Reply #6] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-07-23T15:34:46.663Z*

Hi [@Lost\_in\_Automation](/u/lost_in_automation) ,

It looks like Direct X is failing to register. If the VENUS 6 reinstallation did not resolve the issue, I would recommend trying to manually install Direct X. It can be found within the VENUS installer subfolders.

![image](images/4146_001_e752d6930c6664438458458b901f0f70232a853e.png)

Direct X is what VENUS uses to render the 3D deck view. Without it, you will continue to see the error you are seeing.

---

## [Reply #7] Lost_in_Automation (@Lost_in_Automation)
*Posted: 2024-07-23T17:27:08.845Z*

That was it! Thank you!

---

## [Reply #8] Brad  M. (@Brad)
*Posted: 2025-04-21T23:06:29.680Z*

Did the Hamilton Software team fix this bug?

---

## [Reply #9] Wolfgang Jörg (@joergw)
*Posted: 2025-08-05T15:00:44.218Z*

Is a bugfix available for the 3D / 2D problem with the Smart Load Step

---

## [Reply #10] Alvaro (@AlvaroCuevas_Hamilton)
*Posted: 2025-08-06T13:40:52.402Z*

2D view mode is still not compatible with the new (standard) Run Control, and there are no plans to work on this.

Instead, VENUS 6.3 introduces two changes to mitigate this issue:

- 2D view mode can now only be selected when using Legacy Run Control
- The deck editor now also has a right click > “Select Labware” option in 3D view mode, same as the 2D view mode, to select overlapping labware on any deck site.

[![image](images/4146_001_49f709d57cb7cf68371ec19b2dd5149ce29ab225_2_690x492.png)

image755×539 54 KB](images/4146_001_49f709d57cb7cf68371ec19b2dd5149ce29ab225_2_690x492.png "image")

If there are other reasons to keep using 2D view mode, please let us know.  
Thanks,  
Alvaro

---

## [Reply #11] Wolfgang Jörg (@joergw)
*Posted: 2025-08-06T15:37:36.316Z*

Thank you Alvaro. Overlapping labware was the point to use the 2D view.  
Thank you very much.

---
