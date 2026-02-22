# ActiveX RunControl Libraries

- **Topic URL:** https://labautomation.io/t/activex-runcontrol-libraries/1346
- **Topic ID:** 1346
- **Total Posts:** 4

---

## [Question #1] Ben Thomas (@Bthomas)
*Posted: 2023-04-06T17:34:12.153Z*

Hello,

I was wondering if there is any up to date documentation on the ActiveX RunControl Libraries.  
HxHSLRunControl2Lib  
HxTraceViewLib  
HxTRCFillLib

Currently troubleshooting an issue getting the trace view to populate.

Thanks,  
Ben

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-04-06T18:43:31.338Z*

[@Bthomas](/u/bthomas) - What is the nature of your issue? Internal details of those DLLs should not be required to remedy a run control trace view issue.

If the trace view window cannot be toggled in run control  

[![image](images/1346_001_7f2526e0f906b2ef21078a434e83e1832d247c45.png)

image913×128 11.2 KB](images/1346_001_7f2526e0f906b2ef21078a434e83e1832d247c45.png "image")

Then I would check the following registry values for the affected user:

[![image](images/1346_002_4848074641ea2ba84bb378c200260bc110a1f759_2_690x357.png)

image1472×762 57.8 KB](images/1346_002_4848074641ea2ba84bb378c200260bc110a1f759_2_690x357.png "image")

The first value of the comma delimited value set would be 1 or 0 based on whether the view is toggled active. The rest are the left, right, top, bottom (not sure on the order) but you get the idea.

-Nick

---

## [Reply #3] Ben Thomas (@Bthomas)
*Posted: 2023-04-06T19:08:54.383Z*

This is when running with the HRB Driver controlling Run Control. It creates a Windows Forms view with Run Control console and the TraceView, which has worked in the past but it no longer seems to populate the TraceView with any information. All other functionality is working so I’m trying to narrow down if it was a change on our end or something with a newer version of Venus. This implementation was written before my time and the documentation for it is limited, so I am just seeing if anything does exist for it that would help me debug.

Thanks!  
Ben

---

## [Reply #4] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2023-04-06T20:30:44.301Z*

Hi [@Bthomas](/u/bthomas), I’ll send you a direct message.

---
