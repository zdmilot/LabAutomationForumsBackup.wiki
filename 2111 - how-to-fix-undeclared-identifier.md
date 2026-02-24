# How to fix undeclared Identifier

- **Topic URL:** https://labautomation.io/t/how-to-fix-undeclared-identifier/2111
- **Topic ID:** 2111
- **Total Posts:** 6

---

## [Question #1] LabRx (@LabRx)
*Posted: 2023-09-01T21:37:56.979Z*

Hi All,  
Can anyone help with error 1302. I’m creating a simple LCMS method using Smart Steps

The analyzed file contains HSL syntax errors:

Step at row 3 column 1: error 1302: ‘PTL::Pipette3’ undeclared identifier  
Step at row 5 column 1: error 1302: ‘PTL::Pipette3’ undeclared identifier  
Step at row 9 column 1: error 1302: ‘PTL::Pipette3’ undeclared identifier

---

## [Reply #2] Gareth Price (@Gareth)
*Posted: 2023-09-04T08:44:33.280Z*

Have you imported the PTL library?

---

## [Reply #3] Starrif2263 (@Starrif2263)
*Posted: 2023-09-04T12:15:24.750Z*

I recalled this error. I believe it does not affect the method in run control, and your method will run fine. The error comes from extra PTL libraries in the method folder that comes during the method import step. Deleting them usually fixes the error, but somehow this error harmless.

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-09-05T13:03:18.177Z*

That function was added in VENUS 4 so if you have recently imported methods written in VENUS 3 into your VENUS 4 and selected Overwrite all, it probably overwrote the HSLPTL libraries with an older version.

![HSLPTL_Pipette3.jpg](images/2111_001_HSLPTL_Pipette3.jpg)

Here are the [default HSLPTL library files](https://download.hamiltonsupport.com/wl/?id=sILP5N0RzGyKIn1xnwtAuc6gtHNpZxWv) from VENUS 4. You can try overwriting those in your HAMILTON\Library folder.

Also, as Starrif2263 mentions, double-check that you don´t have any HSLPTL library files imported in your HAMILTON\Methods folder. If in the method there no specific path defined for a library file, VENUS looks for that file in this order:

​1) In the current directory.  
2) In the directory that is listed under the registry key Methods.  
3) In the directory that is listed under the registry key Library.  
4) In the directories that are listed in the PATH environment variable.

I hope this helps!

---

## [Reply #5] LabRx (@LabRx)
*Posted: 2023-09-05T17:45:13.972Z*

Thanks

---

## [Reply #6] Hans-Otto (@yunghans)
*Posted: 2024-12-29T23:09:13.295Z*

ran into the same problem  
thank you so much Eric, you help so many people around the world!  
it is much appreciated

---
