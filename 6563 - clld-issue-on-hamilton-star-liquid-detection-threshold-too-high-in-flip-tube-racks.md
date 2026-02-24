# cLLD issue on Hamilton STAR: liquid detection threshold too high in flip-tube racks

- **Topic URL:** https://labautomation.io/t/clld-issue-on-hamilton-star-liquid-detection-threshold-too-high-in-flip-tube-racks/6563
- **Topic ID:** 6563
- **Total Posts:** 8

---

## [Question #1] donxHam (@donxHam)
*Posted: 2025-09-12T12:32:31.930Z*

Hi everyone,

I’m using cLLD on a Hamilton STAR to detect liquid before aspiration. My samples are in flip tubes, some placed in the cooler (HHC) and others in the blue flip-tube racks.

I noticed that the minimum volume required for detection is very different:

In the cooler, cLLD works fine even with small volumes.

In the blue racks, cLLD does not detect liquid below ~500 µL, which is too high for my stock solutions.

My question: is there a way to change or calibrate this behavior so that cLLD can detect smaller volumes in the blue racks?

Thanks a lot for your help!

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-09-12T14:45:46.300Z*

Hi [@donxHam](/u/donxham) ,

I would recommend checking the taught Z bottom of the tube in the blue tube adapters. Typically, these have excellent grounding for cLLD. If the Z bottom is set too high, then you will start to get Liquid Level errors before the bottom because the channel thinks the bottom is higher than reality.

My recommendation is to teach the position so that the Z bottom is set with a very slight touch to the bottom of the tube and then set the container “Maximum Pipetting Height” to 0.5 or 1 mm to prevent pinching the tip for low volumes.

[![image](images/6563_001_390e3075d2c6c71f98ed2b2975488fd2d55bd8ae.png)

image713×528 19.8 KB](images/6563_001_390e3075d2c6c71f98ed2b2975488fd2d55bd8ae.png "image")

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-09-12T14:48:57.358Z*

If you can send a picture of what the tube looks like in the insert, that would be helpful as well along with other details such as what specific liquid level error you’re getting (Insufficient Liquid or No Liquid Level found), what volume you’re trying to aspirate, etc.

---

## [Reply #4] donxHam (@donxHam)
*Posted: 2025-09-12T18:05:18.399Z*

[![rack2](images/6563_001_ff5e4d629e17e5fb03e3565897584637e81eeefa_2_517x273.png)

rack21168×617 42.9 KB](images/6563_001_ff5e4d629e17e5fb03e3565897584637e81eeefa_2_517x273.png "rack2")

  

[![rack1](images/6563_002_c5393215cbe06a34d0713b0be1ec925f417d1ad6_2_517x262.png)

rack11235×628 46.6 KB](images/6563_002_c5393215cbe06a34d0713b0be1ec925f417d1ad6_2_517x262.png "rack1")

  

[![tube2](images/6563_003_edd098911e2a7bcb572cff68093ceeaf61f91a57_2_517x230.png)

tube21135×506 19.4 KB](images/6563_003_edd098911e2a7bcb572cff68093ceeaf61f91a57_2_517x230.png "tube2")

  

[![tube1](images/6563_004_c66d8581b0535d2bd4b7bc894e106c35594e274a_2_517x231.png)

tube11172×524 15.8 KB](images/6563_004_c66d8581b0535d2bd4b7bc894e106c35594e274a_2_517x231.png "tube1")

Here is the rack with the inserted flip tube. It seems that the pipette is not reaching the bottom, which leads to the “No Liquid Level Found” error. I’m trying to pipette 15 uL of water with 35uL intial in the tube.

---

## [Reply #6] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-09-12T18:49:47.697Z*

Hi [@donxHam](/u/donxham) ,

The seek height and the clearance height both are set really small (2mm from the bottom of the tube). This could explain your cLLD issue as the search is beginning in the liquid. To you it would be just going directly in the tube. You want the seek to start above the tube, so the value should be the full depth of the tube + a little above. The default definition of this tube has the seek height set to 40 mm and the clearance height set to 70 mm.

[![image](images/6563_001_9a1980b556cec1632fef3c772c5d539ec84c86a6.png)

image467×370 11.4 KB](images/6563_001_9a1980b556cec1632fef3c772c5d539ec84c86a6.png "image")

---

## [Reply #7] donxHam (@donxHam)
*Posted: 2025-09-12T19:04:39.792Z*

Hello Brandon! Thank you for your help!  
I just tried with your values and got the same result. I can see that the 50 µL tip goes deep into the tube, but it still doesn’t detect any liquid.

---

## [Reply #8] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-09-12T23:44:37.965Z*

Hi [@donxHam](/u/donxham) ,

Can you confirm the container that was updated was for the flip top tubes? The rack definition you showed was for the CPAC adapter, not the sample tube carrier.

If the container was correct, you may have to close the layout and open back up for changes to take place.

You will know it updated if you see the the channel move fast, then briefly pause and use a slower speed above the tube for the cLLD search.

Can you also confirm you cLLD sensitivity in the aspirate step?

---

## [Reply #9] donxHam (@donxHam)
*Posted: 2025-09-16T14:21:16.729Z*

Hello [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) ,  
I saved the Ham\_24\_RB\_TuR\_1.5ml rack from the ML-STAR library. I believe I have the correct rack (I’m opening the tube with the same sequence).

I’m using the cLLD sensitivity from the labware definition, which is set to High.

---
