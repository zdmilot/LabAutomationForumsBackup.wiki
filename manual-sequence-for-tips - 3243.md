# Manual sequence for tips

- **Topic URL:** https://labautomation.io/t/manual-sequence-for-tips/3243
- **Topic ID:** 3243
- **Total Posts:** 3

---

## [Question #1] Nikolay (@Nikolay)
*Posted: 2024-03-22T15:33:16.797Z*

Hi all,  
Is there a way to guide Hamilton 1000uL to a specific box of tips / specific column of tips in a box? I’d imagine this could be achieved via manually defined seqeunced, but whenever I add a box of tips to the deck they are automatically assigned as “system managed sequences” and I can’t find how to override this?  
![image](images/3243_001_dc0a138245ef225889c05654119d765cee2707b5.png)

I’m trying to designate some tips as reusable , while keeping others as disposable (the easiest would be per box/rack designation).

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-03-22T15:49:10.548Z*

Hi [@Nikolay](/u/nikolay) ,

See this post which goes over the system managed tip sequence more.

<https://forums.pylabrobot.org/t/weird-behaviour-of-tip-sequences/2448/4?u=brandonbare_hamilton>

In general, creating a sequence for tips on the deck layout will automatically remove those positions from the system managed tip sequence. This will allow you to have multiple sequences for tips and be able to use the system managed tip sequence for the tips you don’t plan on re-using.

---

## [Reply #3] Nikolay (@Nikolay)
*Posted: 2024-03-22T15:52:44.962Z*

Thank you [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) !

---
