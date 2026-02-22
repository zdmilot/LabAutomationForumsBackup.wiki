# Unable to find a Data Definition whose name and instance match HxPars and 9876q2368974r278964blablaguid

- **Topic URL:** https://labautomation.io/t/unable-to-find-a-data-definition-whose-name-and-instance-match-hxpars-and-9876q2368974r278964blablaguid/7043
- **Topic ID:** 7043
- **Total Posts:** 2

---

## [Question #1] pud (@pud)
*Posted: 2025-12-23T18:24:59.318Z*

Has anyone seen this before? It’s happening when I run a .wfl that loops through a file with method name and some parameters, and activates tasks based on the contents of that file. It’s happening at a consistent spot if I run a specific file, but not when I read the file in and force the wfl to skip the rows before the point where this error pops up when I run the full thing.

---

## [Reply #2] pud (@pud)
*Posted: 2025-12-23T21:51:25.295Z*

Update: it seems to have something to do with labware movement that Venus is, I suspect, tracking in a vain attempt to protect me from doing weird stuff. This was happening when I was running a method that moved labware after having moved it in a previous method in the same workflow.

---
