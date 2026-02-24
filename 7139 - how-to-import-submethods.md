# How to import submethods

- **Topic URL:** https://labautomation.io/t/how-to-import-submethods/7139
- **Topic ID:** 7139
- **Total Posts:** 8

---

## [Question #1] KevinJ (@KevinJ)
*Posted: 2026-01-16T21:10:39.519Z*

Hello, noob question here:

Is there any way I can build a librairy of submethods that I can easily import to any new method?

For instance, I have this set of actions which is always the same in all my methods:

- Pickup tips
- Apisrate from reservoir X
- Dispense in labware whatever
- Eject tips

Instead of re-writting it everytime, I would like to create a file (probably smt) that I can import to any new method I create. I usually do the copy paste from old method to new one but I would like to start building a proper toolbox for my future experiments while cleaning my code.

How do you guys do it?

Thanks a lot!

---

## [Reply #2] Tom (@TDUB)
*Posted: 2026-01-16T23:38:18.215Z*

Hi KevinJ, I looked into this and decided to go with a template library instead of a submethod library. My understanding is that the submethod library steps “exist” in the submethod library such that when that smt is changed (if ever), then all methods that use that smt will be updated as well. Of course this can be a good or a bad thing. The template library is similar but it handles this part in a different way. For a submethod in a template library, when you pull that submethod into your method, that is essentially like copying and pasting the steps. Meaning you can change those steps in the submethod and it will only impact that method, not all methods that use that submethod from the template library. If you want to make multiple derivatives of that submethod in the same method you can. Just pull it over multiple times. Each time it creates a new submethod in your method.

---

## [Reply #3] Patrick (@PatrickM)
*Posted: 2026-01-17T10:45:32.986Z*

There is an explicit option to create an smt library in Venus (File → New → Submethod library, or something like that).

I would recommend separating the libraries by function, eg. tip habdling, pipetting, sequence handling etc. Makes your life easier.

---

## [Reply #4] KevinJ (@KevinJ)
*Posted: 2026-01-18T00:15:32.581Z*

hi Patrick,  
Indeed, you are right. Great thank you!  
I was more looking into converting a method into smt but I guess I will just quickly rebuild it. Thanks a lot for your help!

---

## [Reply #5] KevinJ (@KevinJ)
*Posted: 2026-01-18T00:21:47.472Z*

Hi there,  
Thanks a lot for your answer.  
Yes, from what I understood:

- Sub librairy : toolkit that can be used in many methods. If the smt is modified, all the methods are affected
- Sub template: more like a starting point to do not start from scratch everytime. LIke you mentionned: it is kind of like a copy paste that becomes local.

The thing that I still didn’t figure out is: is it possible to create a method directly from that librairy template? Or it is just better to create a generic MED file that contains the steps that I always use (initialize, subs) and just copy/paste rename everytime.

---

## [Reply #6] Tom (@TDUB)
*Posted: 2026-01-18T05:09:54.975Z*

The way it works for me is that the specific template library contains several submethods (a template library is essentially identical to a sub method library except in the way it handles changes and instances). Those can be anything, like an initialize submethod that in my case initializes the hamilton, heater shakers, centrifuge etc. When i create a new method i drag that in. Then if you have a specific pipetting pattern, then you could make that as a submethod in your template library. For example, i have specific serial dilution, aliquotting, and spin/aspirate/shake steps that i drag in and modify as needed.

---

## [Reply #7] KevinJ (@KevinJ)
*Posted: 2026-01-20T20:23:59.727Z*

Ok great.  
I played a bit with that and now I have a strange bug.  
When I create a sub method librairy, the tool panel on the left is almost empty.  
I do not see my ML\_STAR, no gripper, almsot nothing:

[![image](images/7139_001_c34b8deb3fda786f8bc7310440cae3c1783edd34_2_690x465.jpeg)

image1296×874 113 KB](images/7139_001_c34b8deb3fda786f8bc7310440cae3c1783edd34_2_690x465.jpeg "image")

I have tried to attach my deck to the librairy, load the librairy directly from a submethod but it remains empty. I also tried to load the HSLML\_STARLib.hsl etc.

Normally, I would have that:  

[![image](images/7139_002_20b77a3846e4e823901c6657bdd59418300e95e4_2_318x499.jpeg)

image525×824 116 KB](images/7139_002_20b77a3846e4e823901c6657bdd59418300e95e4_2_318x499.jpeg "image")

Any idea on what could be the problem?

Thank you!

---

## [Reply #8] KevinJ (@KevinJ)
*Posted: 2026-01-20T20:32:39.711Z*

Got my answer by digging:  
right click on the tab of the sub  
Edit  
add: instrument  
ML\_STAR

---
