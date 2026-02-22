# Dispense multiple plates simultaneously

- **Topic URL:** https://labautomation.io/t/dispense-multiple-plates-simultaneously/4504
- **Topic ID:** 4504
- **Total Posts:** 6

---

## [Question #1] L001 (@L001)
*Posted: 2024-09-06T00:38:31.374Z*

How do i make Hamilton (microlab STAR) to dispense in multiple plates at the same time? I am able to make each probe that i have interest (4) span across their positions (sequence structure: plate 1 A1, plate 2 A1…), but they are not dispensing simultaneously. Instead, hamilton use the first one on the A1 position of the first plate, the second probe wait until the first finish and them the second probe dispense on the A1 position of the second plate.  
![image](images/4504_001_7891d81652db66d7ea444af9b69ec04d0a45a37b.png)

I am using single step dispense without any previous preparation. 1ul for testing purposes. The robot is able to reach H1 without any issue on each plate…but it’s slow.

Thank you.

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-09-06T13:17:18.598Z*

Hi [@L001](/u/l001) ,

What is the X coordinate for each plate? If they are different in any way, then you will see the serpentine movement as the channels must move to traverse height prior to dispensing to safely move to the next X coordinate.

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-09-06T13:25:34.289Z*

Also, if you could share how your sequence is set up and/or provide a copy of your method, we could help better diagnose. It may also just be a matter of sorting your sequence.

---

## [Reply #4] L001 (@L001)
*Posted: 2024-09-06T20:02:36.063Z*

Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) and [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)

Splendid suggestion [@BrandonBare\_Hamilton](/u/brandonbare_hamilton). Your solution was comfortable to apply and the result could be seen instantly. In fact, my plates were slightly misaligned on X coordinate and the robotic arm tried to adjust constantly.

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) here is how i built my sequence:  

[![image](images/4504_001_e83c887e96e982acd27f001610a0b6b2fed0af43.png)

image414×617 5.05 KB](images/4504_001_e83c887e96e982acd27f001610a0b6b2fed0af43.png "image")

  
I tried to build it on Venus to avoid another dependence in my method but i found no easy way to do it.

On method i am reading it like this:

[![image](images/4504_002_7682f5d5074995ea286951e0379169c710dc4b68.png)

image823×277 21 KB](images/4504_002_7682f5d5074995ea286951e0379169c710dc4b68.png "image")

All the best!

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-09-06T20:13:00.698Z*

Of course [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) called it. Thanks for the follow up confirming the solution!

You could make this sequence in the sequence editor using the Fixed (single) channel Selection Tool (tedious, but you would just select each well individually to build the sequence). It would get complicated though if you ultimately want have a variable number of plates 1-4 so it may be more prudent to use a worklist as you’ve shown for utmost flexibility.

---

## [Reply #6] Kalpesh Gupta (@Kalpesh)
*Posted: 2024-09-11T02:18:21.067Z*

Also u can try to sort with some sort libraries which hamilton have they have option to sort based on plate wise or channel wise

---
