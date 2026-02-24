# Library for re-racking of tips in partially filled racks?

- **Topic URL:** https://labautomation.io/t/library-for-re-racking-of-tips-in-partially-filled-racks/4217
- **Topic ID:** 4217
- **Total Posts:** 4

---

## [Question #1] cdm (@cdm)
*Posted: 2024-08-01T17:06:03.755Z*

Does anyone know of a library that can help with re-racking of tips on deck? (i.e. consolidating partially full racks). We often have racks with a just a few tips, and dont want to manually move them due to contamination concerns. We use an MPH, and often have 10+ partially used racks with <16 tips in each, at the end of the run. In total, I have 18 racks of tips on deck, 3 different tip types.  
I wrote a method that will re-rack the tips, but it’s slow because it works one rack at a time, because I’m not very confident at VENUS (venus 4). Essentially, I treat each rack independently. The user states the location of tips in one source rack, and tips in one destination rack - and the starlet then moves them to an empty location in the destination rack. I assume other labs must face the same issues, and so perhaps there is a library for this?

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-08-01T17:28:41.245Z*

Check out this thread with some approaches you can implement!

![](images/4217_001_48.png)
[Automated partial tip rack consolidation](https://labautomation.io/t/automated-partial-tip-rack-consolidation/3464) [Hamilton (Venus)](/c/hamilton-venus/7)

> Hi all,
> Curious if any of you have devised any solutions to this:
> Our lab is running STARs constantly, with dozens of methods and variable inputs to each. This results in a mess of partially used tip racks that have to be manually consolidated regularly. I am hesitant to implement tip counting libraries to combat this since the user experience would become more variable. Additionally, many of these patterns are left by the CO-RE head, which the library doesn’t really tackle.
> Any outside the b…

---

## [Reply #3] Pascal Houtzager (@Pascal)
*Posted: 2024-08-08T07:45:26.673Z*

You need the STAR-Tools suite build by Brandon Bare.

Some say he lives, breaths and eats Venus.

---

## [Reply #4] cdm (@cdm)
*Posted: 2024-08-08T13:14:35.399Z*

Wow - just took a look and they are great (for this and a few other things!). Really appreciate the feedback.

---
