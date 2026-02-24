# Modifications of Labware .tml

- **Topic URL:** https://labautomation.io/t/modifications-of-labware-tml/3244
- **Topic ID:** 3244
- **Total Posts:** 3

---

## [Question #1] Nikolay (@Nikolay)
*Posted: 2024-03-22T16:07:54.236Z*

Hello,  
I am trying to repurpose Alpaqua\_MagEx.tml to another magnet we use but don’t have a labware defintion for (DynaMag-96 side skirted 12027). I thought the main difference would be in the labware hight (Alpaqua is taller compared to DynaMag). I tried reducing these hight parameters in the labware definitions neither seem to make any differece - CORE grippes are released too high above the magnet and the plate drops down by few cm a free fall. The workaround I have at the moment is to adjust magnets location on the deck and artificially reduce Z coordinate. This sort of works but I’d like to figure out how to do this properly / correctly. Could anyone provide guidance or share relevant links please?  

[![image](images/3244_001_ba62d84cd72ac0b94f17f7dc669404aa897df53a_2_634x500.png)

image1290×1017 32.4 KB](images/3244_001_ba62d84cd72ac0b94f17f7dc669404aa897df53a_2_634x500.png "image")

  

[![image](images/3244_002_40ec61e88bd8cfd2f3301e5085f8b6d424facbc5_2_662x500.png)

image1310×989 19.8 KB](images/3244_002_40ec61e88bd8cfd2f3301e5085f8b6d424facbc5_2_662x500.png "image")

I also tried to define the new magnet as a simple rectangular container / 96 well plate but could not stack the real plate on top of the ‘fake’ magnet plate on the deck, at least visually. This same stacking works fine (rendered correctly in 3D) with the Alpaqua\_MagEx.tml which is why it feels like a better approach.

UPD - I resolved stacking of rectangular container by updating stack height (lame miss on my end)

---

## [Reply #2] Drake (@drake.johnson)
*Posted: 2024-11-01T17:20:05.921Z*

Sorry to revive this topic, but I am in a similar boat; wondering if you ever obtained the labware definition for the DynaMag-96 side skirted?

---

## [Reply #3] Nikolay (@Nikolay)
*Posted: 2024-11-04T08:57:32.140Z*

Hi [@drake.johnson](/u/drake.johnson) - no, I switched to Alpaqua magnets so didn’t pursue this further. Regardless, I found that the best work around is to just teach plate position when it’s on the magnet and this does the trick (unless you want to move the magnet itself?)

---
