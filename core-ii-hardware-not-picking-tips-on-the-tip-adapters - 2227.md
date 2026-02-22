# CORE II Hardware not picking tips on the Tip adapters

- **Topic URL:** https://labautomation.io/t/core-ii-hardware-not-picking-tips-on-the-tip-adapters/2227
- **Topic ID:** 2227
- **Total Posts:** 7

---

## [Question #1] Starrif2263 (@Starrif2263)
*Posted: 2023-09-26T18:11:31.837Z*

Hello,

I have been struggling with an issue with CORE II channels for a while now I think found the route cause. We routinely use the LVK to compare the performance of the Liquid Classes for CORE I vs CORE II. My system has CORE II channels and heads now, and for the past month we have been getting negative value in the LVK reading when the tips are picked up from the adapter. I have supected for a while that the head was not making a good seal with the tips. I took pictures today and voila. The tips failing (50 and 300 standard) in LVK seem to be the one no fully engaged the channels. The tips are also CORE II if you wonder. Notice the gap between the top of the tips and the barrel.  

[![20230926_131144](images/2227_001_3a7ebe6c1d0902a844ec3522b8d8e2ab00b0a5bb_2_375x500.jpeg)

20230926\_1311441920×2560 232 KB](images/2227_001_3a7ebe6c1d0902a844ec3522b8d8e2ab00b0a5bb_2_375x500.jpeg "20230926_131144")

  

[![20230926_130544](images/2227_002_2e28fd8f32b1f9b71efdfc5efbf4d18a44356b25_2_375x500.jpeg)

20230926\_1305441920×2560 196 KB](images/2227_002_2e28fd8f32b1f9b71efdfc5efbf4d18a44356b25_2_375x500.jpeg "20230926_130544")

To the Hamilton team, are there any adjustments available for make these tips seat better on the 96-core head when picked up form the adapter? Note that for the 1000uL and SLIM, the 96 CORE works well when the tips are on the adapter. Also, the head has no issue with 50 and 300 tips in the wafer.  

[![20230926_131354](images/2227_003_092699bf9ae35e9d0a206ba620bed2af96b85de0_2_375x500.jpeg)

20230926\_1313541920×2560 298 KB](images/2227_003_092699bf9ae35e9d0a206ba620bed2af96b85de0_2_375x500.jpeg "20230926_131354")

Thanks,

---

## [Reply #2] bowlineknot (@bowlineknot)
*Posted: 2023-09-26T19:05:48.249Z*

Are you using CORE I tip support or CORE II tip support?

I believe there is a notice out there for shifted tip pick up and CORE II hardware on MPH.

---

## [Reply #3] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-09-26T19:12:43.928Z*

[@Starrif2263](/u/starrif2263) - CORE II stop discs are just slightly longer than CORE I and may make contact with neighboring surfaces close to the same height (eg. tip wafers) of the adapter during partial tip pickups (of certain tip types) when using a tip adapter. In such instances, the tip pickup quality is affected as you observed. This is likely the case here.

To resolve this issue, Hamilton came out with an updated CORE II tip adapter and labware definition, which seats the tip collars at a different height. This adapter is available free of charge for existing customers using tip adapters affected by this issue.

Let me know if you need any assistance getting in touch with your local sales support, which can arrange for this to be shipped out to you.

Additionally, if possible another option is to modify the deck layout so that the location of the tip adapter is clear of any neighboring obstructions.

Thanks.

-Nick

---

## [Reply #4] Starrif2263 (@Starrif2263)
*Posted: 2023-09-27T21:10:48.539Z*

Thanks [@NickHealy\_Hamilton](/u/nickhealy_hamilton), I will reach out to my local rep for an exchange. Are the core II tip adapter physically different than the CORE I adapter? Like shape or color? I have systems that are still CORE I, I would not want to have them mixed up.

Thanks again

---

## [Reply #5] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-09-27T21:25:24.496Z*

[@Starrif2263](/u/starrif2263) - The CORE II adapters are slightly taller and have ‘CORE II’ laser etched to the front.

Thanks.

-Nick

---

## [Reply #6] bowlineknot (@bowlineknot)
*Posted: 2023-09-27T21:34:31.200Z*

Just a thought.  
You can add a barcode label to the tip adapter and set the barcode mask in Venus to: TIPADAPTERII

That way when you do autoloading you can check that the correct adapter is used and loaded onto the tip carriers.

---

## [Reply #7] Starrif2263 (@Starrif2263)
*Posted: 2023-09-27T22:23:30.948Z*

Great suggestion [@bowlineknot](/u/bowlineknot).  
Thanks

---
