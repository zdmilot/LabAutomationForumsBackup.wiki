# Visual_NTR_Library help

- **Topic URL:** https://labautomation.io/t/visual-ntr-library-help/3604
- **Topic ID:** 3604
- **Total Posts:** 3

---

## [Question #1] Lost_in_Automation (@Lost_in_Automation)
*Posted: 2024-05-09T17:57:08.715Z*

I am trying to use the “MPH\_TipCounter\_Edit” fill in all the appropriate parameters and when I run the method, receive this error:  
![image](images/3604_001_a7d622ef1a85b2df4b501096cba35c21f536891d.png)

I do not know what this error is indicative of. Has anyone experienced this?

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-05-09T20:05:04.926Z*

Hi [@Lost\_in\_Automation](/u/lost_in_automation) ,

That is the error you get when a sequence references a position that the labware doesn’t support. For example, using numeric position ids on a labware that only accepts alpha numeric positions.

I suspect you may have another accidental labware added to your tip sequence that is actually causing this error. I would suggest tracing the tip sequence before this call to see if there is any other labware that shouldn’t be a part of the sequence.

---

## [Reply #3] Lost_in_Automation (@Lost_in_Automation)
*Posted: 2024-05-13T15:09:11.708Z*

Thank you! This has helped me discover my issue!

---
