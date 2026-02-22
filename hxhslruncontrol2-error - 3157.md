# HxHslRunControl2 error

- **Topic URL:** https://labautomation.io/t/hxhslruncontrol2-error/3157
- **Topic ID:** 3157
- **Total Posts:** 3

---

## [Question #1] Oleksandr (@Oleksandr)
*Posted: 2024-03-11T09:05:12.517Z*

Hi all!

Does anyone know how this error become? We can’t do daily and weekly maintenance, can`t run methods… On friday everything was alright, and today we just turned on PC and Device and see it.

[![Maintenance_error](images/3157_001_afda2b7b835dd572f8f2bbeb56905d4afc41b712_2_690x220.jpeg)

Maintenance\_error1899×606 84.4 KB](images/3157_001_afda2b7b835dd572f8f2bbeb56905d4afc41b712_2_690x220.jpeg "Maintenance_error")

---

## [Reply #2] Stefan Golas (@Stefan)
*Posted: 2024-03-11T14:58:01.157Z*

Looks like theres a few posts already referencing “undeclared identifier” errors, it has to do with a library import. Check that the file path referenced in your library import points to a file that contains the functions you are trying to import

---

## [Reply #3] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-03-11T18:10:28.459Z*

Hi [@Oleksandr](/u/oleksandr) ,

I have a few questions to try and troubleshoot:

- What version of Venus are you running?
- Was any method or library imported to your computer on Friday?
- Do you see any HSLStrLib files in the Method folder?
- Are any other methods experiencing Syntax errors?

---
