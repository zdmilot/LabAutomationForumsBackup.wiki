# Simple Transfer using CO-RE 96 Head from 96 plate to 384 (more then one copy)

- **Topic URL:** https://labautomation.io/t/simple-transfer-using-co-re-96-head-from-96-plate-to-384-more-then-one-copy/2320
- **Topic ID:** 2320
- **Total Posts:** 6

---

## [Question #1] Oleksandr (@Oleksandr)
*Posted: 2023-10-18T14:41:53.093Z*

Hello everybody!

Could you help me to figure it out. In the manual (Software Programing) shows how to do just transfer from four 96 plate to one 384 using ML\_Star steps (CO-RE 96 Aspirate and Despense) put it all in a loop, but what if I have more then one 384 plate and with different volume? For example: four 96 plate to three 384 plate ( 1 plate - 50 ul, 2 plate - 70 ul, 3 plate - 90ul)

I can do it olny using sinlge steps. Is there any other options?

THANKS A LOT!!

---

## [Reply #2] hoai nguyen (@chips-a-hoai)
*Posted: 2023-10-18T15:19:12.802Z*

you can make the aspirate/dispense volume be a variable that changes after each loop.

---

## [Reply #3] John (@Kastronaut)
*Posted: 2023-10-18T16:48:18.717Z*

[@chips-a-hoai](/u/chips-a-hoai) nailed it. [@Oleksandr](/u/oleksandr) This is the best way to do it, it makes it clean and you can separate each loop easily.

The steps would be as follows:

Loop (Vol1 in this loop)  
Tip Pickup  
Aspirate from source 96  
Dispense into 384  
Tip Eject

Repeat 2x more for Vol2 and Vol3.

---

## [Reply #4] Matt Newsom (@mnewsom)
*Posted: 2023-10-18T17:41:46.042Z*

I think something like this would work:

[![image](images/2320_001_b04dbd7429b8f40bc7f016614f0ac0bed1c80d64_2_478x500.png)

image729×761 61.3 KB](images/2320_001_b04dbd7429b8f40bc7f016614f0ac0bed1c80d64_2_478x500.png "image")

The variables at the start can be dynamic and tucked in a user interface. A single method would hit any permutation of 96w plates and 384w plates you have the deck space for.

The sequence variables are set on the deck layout and would consist of something like:

seq\_96w\_src\_plates = Plate1\_src96, Plate2\_src96, Plate3\_src96…PlateN\_src96 and so on  
seq\_384w\_dest\_plates = Plate1\_dest384…

Two loops:  
Outer loop runs over the 384w plate number.  
Inner loop runs over the 96w plate number and handles the aspirations. The array created at the beginning is holding the volumes set to the loop counter of the 384w loop to get the volume.

Once the inner loop iterates through all the 96w plates, it will exit and increment the 384 sequence by 384 to get to the second 384w plate.

note: I didn’t bother trying to run this so there might be some funny issues. Did see that I have an array volume at 70 and use 50uL tips…

edit: also noticed that my 384 sequence incrementing is in the wrong spot ![:man_facepalming:](https://labautomation.io/images/emoji/twitter/man_facepalming.png?v=12 ":man_facepalming:") how embarassing

---

## [Reply #5] Oleksandr (@Oleksandr)
*Posted: 2023-10-19T07:01:58.352Z*

Looks good, but I want to do it with one Tip Pick up for one quadrant.  
Aspirate from source 96  
Dispense into 384 - first quadrant  
Aspirate from source 96  
Dispense into 384 - quadrant  
Aspirate from source 96  
Dispense into 384 - quadrant  
Tip Eject  
and then others quadrants from next 96 plates

---

## [Reply #6] Matt Newsom (@mnewsom)
*Posted: 2023-10-19T16:51:21.093Z*

Just a quick update:

This should still be possible with a slightly adjusted version of my method up top with some minor edits/bug fixes.

[![image](images/2320_001_17bcc68a790ca843ed102b51e19207e1936884f2_2_466x500.jpeg)

image746×800 204 KB](images/2320_001_17bcc68a790ca843ed102b51e19207e1936884f2_2_466x500.jpeg "image")

(edit: sorry had the the wrong loop counter variable in there, should have been 4 instead of 3)

You’ll need to generate a specific 96 and 384 sequence for this in your layout (or build it dynamically).  
The 96 sequence is pretty easy, it’s just all of your 96w plates. The 384 sequence in your case would be Plate1\_Quadrant1, Plate2\_Quadrant1,P3-Q1, P4-Q1, P1-Q2, P2-Q2… P4-Q4. You can select these with the 96 stamp tool pretty easily in the layout editor.

Overall it follows a similar logic but the loops were switched (inner = 384 and outer =96) and the tip pickup/dropoff were moved outside of that inner loop.

In order to accommodate a variable number of 384w plates, the 384w sequence has to be incremented to match for this. This is maxed out at 4 384w plates the way I’ve implemented it. I think you can just add 96 to the int\_384\_increment value for every additional 384w plate you have in your sequence and that would work, but I didn’t bother testing that. You could also do the calculations in HSL instead of with the assignment with calc steps.

One of many ways to approach the problem!

---
