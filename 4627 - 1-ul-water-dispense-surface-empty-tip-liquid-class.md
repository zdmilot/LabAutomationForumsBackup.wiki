# 1 uL water dispense (surface empty tip) liquid class

- **Topic URL:** https://labautomation.io/t/1-ul-water-dispense-surface-empty-tip-liquid-class/4627
- **Topic ID:** 4627
- **Total Posts:** 3

---

## [Question #1] Devin (@djunk)
*Posted: 2024-10-03T21:42:46.584Z*

Do any of yall have a custom Hamilton STAR liquid class for 1 uL water dispenses (surface empty tip). I would also be interested in any liquid classes built for 1 uL dispenses of viscous (50% glycerol) liquids.

For now I plan on using the default “Tip\_50uLFilter\_Glycerin80\_DispenseSurface\_Empty” but thought others might have cooked up something they like better.

Thanks for the help team ![:saluting_face:](https://labautomation.io/images/emoji/twitter/saluting_face.png?v=12 ":saluting_face:")

---

## [Reply #2] Kalpesh Gupta (@Kalpesh)
*Posted: 2024-10-04T01:29:42.593Z*

i have the 2ul water dispense. thats the lowest we go with hamilton

---

## [Reply #4] Alexander Baza (@Abaza)
*Posted: 2024-10-04T16:42:47.660Z*

It is possible to do a 1uL dispense but you will need to waste a little in your tip in order to do so.  
Also should note the process below is for a 96 Head. For single channels I have one too and it is much easier since its individual channels.

I have 1uL dispense for tapestation prep. Currently I have the asp and disp flow rate set to 1uL/s. I have 1uL of blowout. Let me see what my settings are for the correction curve.  
Currently I have it do the following:

1. aspirates 3uL from the source
2. 1uL back to the source (as a prime)
3. move commands to touch the tip on each side of the well of the source plate to remove any trace liquid on the tip
4. then 1uL to the destination and again perform move commands to touch the tip on each side of the well of the destination plate since the target volume is so small
5. Trash the last 1uL with the tip into the waste.  
   When comparing the results to a manual pipette of 1uL my results are less than 10% difference.  
   Hope that helps!

---
