# Venus 4 Liquid Class Aqueous Solution Option Not Found

- **Topic URL:** https://labautomation.io/t/venus-4-liquid-class-aqueous-solution-option-not-found/5072
- **Topic ID:** 5072
- **Total Posts:** 4

---

## [Question #1] S (@Ham)
*Posted: 2024-11-13T19:48:05.850Z*

Hello! I am trying to figure out how to gain this “Aqueous Solutions” option in Liquid Class settings. I am using Venus 4 and I cannot find it in the drop down menu.

![image](images/5072_001_216b90745af518b97b2677c1179c2eebd7473a05.png)

Thank you!

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-11-13T21:25:23.202Z*

Hi [@Ham](/u/ham),

That list of Liquids is customizable by adding any desired liquid name to a User-Defined Liquid Class. As long as a single User-Defined Liquid Class exists in the Liquid Class Editor with that Liquid name, it will be populated in the drop-down. To add a Liquid to this list: click in the Liquid parameter space, delete the current name, type in desired Liquid name, then close the Edit Liquid Class window using the ‘OK’ button. When opening any other Liquid Class, the new Liquid name should populate the drop-down.

![{F544EF80-40B3-4C96-A7B9-ADA6D7F36C85}](images/5072_001_1f65b0ab1e7b5ba09d751312b3083e2ebdcc6627.png)

![{480D8B08-608A-45CE-AC4A-DCF278583ACC}](images/5072_002_f61e0e21b1594a5c2662478b33ef40d8711cb84d.png)

Alternatively, adding a pre-existing Liquid Class to the database by way of a Importing a Method or Liquid Class will also populate the Liquid drop-down list.

Thank you,  
Dan

---

## [Reply #3] S (@Ham)
*Posted: 2024-11-14T19:54:26.785Z*

Thank you very much! So it is strictly just used to name the liquid, it is not attached to any additional parameters beyond what is edittable in the liquid class editor?

---

## [Reply #4] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-11-14T20:11:34.099Z*

That is correct.

---
