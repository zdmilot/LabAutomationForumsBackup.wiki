# LoadAndMatch Powerstep empty Barcode array

- **Topic URL:** https://labautomation.io/t/loadandmatch-powerstep-empty-barcode-array/7156
- **Topic ID:** 7156
- **Total Posts:** 4

---

## [Question #1] Cem (@Cem96)
*Posted: 2026-01-21T15:24:16.268Z*

Hey There,

I’m using the LoadAndMatch Powerstep but the returned arrays of scanned barcodes are empty.

Scanning barcodes via a Hamilton build submethod works just fine.

Also stuff like setting MlStarCarNoBarcodeRead to 0 in the Labware propertys is taken care of.

Im trying to load a mixed carrier as source carrier.

I have the feeling im overlooking something here..  
It would just be nice to use the powerstep instead of doing it via the simple steps.

Maybe one of you has an Idea, I could also provide a .pkg file or something if required.

Thanks ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=14 ":slight_smile:")

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2026-01-21T19:17:45.747Z*

Hi [@Cem96](/u/cem96) ,

Is this in a simulated environment? The LoadAndMatch Powerstep will only return values for barcodes that have been matched with the worklist. In simulation, the barcodes are always read as “Barcode01”, “Barcode02”, etc. Unless your worklist is using those values, it has nothing that can be matched.

---

## [Reply #3] Cem (@Cem96)
*Posted: 2026-01-22T05:06:15.447Z*

Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton)

sadly im not in simulation mode.  
I will for now just continue without using the powerstep and try to do it with simple steps.

I have a Hamilton representative in house in 2 weeks if we cant find a solution here, i will ask them to help me out and im gonna post the results here.

Edit: I should clarify that the “scanned barcodes” output array of the power step is empty in real runs though other outputs like “barcodes without match” get populated. Running in simulation returns the expected “Barcode01” etc. and matches them successfully to my dummy worklist.

But thanks anyways ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=14 ":slight_smile:")

---

## [Reply #4] Cem (@Cem96)
*Posted: 2026-01-22T16:24:05.827Z*

I did some experimenting and it seems that the power and smart steps maybe expect the Labware files in “C:\Program Files (x86)\Hamilton\Labware”

everything thats stored here just dont works:  
C:\Program Files (x86)\Hamilton\DualMassStarLet\CompanyName\CustomMethod\Labware.

I dont know if and how this makes sense, but yeah it works now ![:sweat_smile:](https://labautomation.io/images/emoji/twitter/sweat_smile.png?v=14 ":sweat_smile:")

Im going to verify this behavior further and come back to this topic with some more info.

---
