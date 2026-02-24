# Autoloader getting confused

- **Topic URL:** https://labautomation.io/t/autoloader-getting-confused/5863
- **Topic ID:** 5863
- **Total Posts:** 6

---

## [Question #1] Kate (@TechsupportCLS)
*Posted: 2025-04-10T16:57:03.862Z*

Hi!

I’ve encountered a weird issue with a method that was previously working. When it is loading carriers there is a specific carrier that it will load, then instead of advancing to the next carrier it tries to load the next carrier into the position it just loaded which fails because it is a different kind of carrier so obviously the barcodes don’t match. The deck layout is accurate to the deck and the carrier load steps are accurate as far as I can tell.

Has anyone else had this issue?

---

## [Reply #2] colin wehrhan (@cwehrhan)
*Posted: 2025-04-10T17:05:17.156Z*

What error settings do you have on the Load command?

---

## [Reply #3] Brad  M. (@Brad)
*Posted: 2025-04-10T23:36:16.945Z*

Any chance that the second carrier it tries to load is a single-track carrier like a SMP\_CAR\_32\_A00?

If so, this is happening because the teach point on the 1-track carrier has “rolled” that carrier over onto the previous track, so geometrically it “thinks” that 1T carrier is on that other track that you’d just loaded. The trick to fixing this is to ensure your teach point in the 1T carrier is correct, and if it is, to use VirtualLabware to fake that carrier location during the loading process and then reset it to the real teachpoint after the loading processes.

---

## [Reply #4] Kate (@TechsupportCLS)
*Posted: 2025-04-11T16:39:21.339Z*

The default error settings it looks like  

[![image](images/5863_001_fc28743e89b7603d128e495e4e4a548092b7d7a6.png)

image711×571 19.9 KB](images/5863_001_fc28743e89b7603d128e495e4e4a548092b7d7a6.png "image")

---

## [Reply #5] Kate (@TechsupportCLS)
*Posted: 2025-04-11T16:40:04.061Z*

It is in fact SMP\_CAR\_32. I’ll try out the VirtualLabware. Thank you!

---

## [Reply #6] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-04-11T18:28:02.653Z*

Hi [@TechsupportCLS](/u/techsupportcls) ,

The easiest way to adjust the X coordinate so that it does not affect loading is to set the x offset of the containers within the rack definition. See the post below:

![](images/5863_001_1090_2.png)
[Method Deck Issue](https://labautomation.io/t/method-deck-issue/4716/2) [Hamilton (Venus)](/c/hamilton-venus/7)

> Hi [@automation\_viome](/u/automation_viome) ,
> Can you confirm the 2T tube carrier is snapped on to the deck? See below for an example:
> [[image]](images/5863_002_806bd4fdf8cb81bfd286c0f1ca615292bef83230.png "image")
> Can you also confirm the X location when you see it shift to the left?
> [image]
> This issue is typically seen when the coordinate of the tube carrier is shifted too far to the left or right. Venus takes this location into consideration when determining the track. If it is shifted too far to the left, it will round down to the earlier track.
> If you need to shift the loca…

---
