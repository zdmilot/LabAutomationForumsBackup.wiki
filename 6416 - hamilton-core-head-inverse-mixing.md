# Hamilton CORE Head Inverse Mixing

- **Topic URL:** https://labautomation.io/t/hamilton-core-head-inverse-mixing/6416
- **Topic ID:** 6416
- **Total Posts:** 10

---

## [Question #1] Matt Spaziani (@spazianim)
*Posted: 2025-08-08T20:39:25.812Z*

Hey all! Could use some suggestions. In my lab, we are trying to pipette mix some particularly thick liquids that are also prone to settling. What we have found is that the two “normal” mixing methods that Venus provides are to have the tips stay stationary or to have it move down with the aspirate and up with the dispense. This has proved ineffective, and what I want to do is “inverse mixing,” where the liquid is aspirated from the bottom and then dispensed into the top of the same well. Has anyone attempted this before? Does Venus have functionality for this, or will I have to get creative in order to make it happen? Any advice would be welcome!

---

## [Reply #2] Hans-Otto (@yunghans)
*Posted: 2025-08-08T21:05:14.484Z*

just wondering: is your liquid somewhat controlled?  
since you do not worry about clots or empty wells/insufficient liquid, different liquid class (viscosity, etc)

---

## [Reply #3] Hans-Otto (@yunghans)
*Posted: 2025-08-08T21:13:50.945Z*

You can make this yourself I think.  
How about this approach:

- make the tip go X mm above the bottom of the container
- aspirate step 1: aspirate 0 uL, but set mixing volume to Y uL which suits your needs (not too much (air), not too little (ineffective mixing)), and as many cycles as you need
- liquid following off during aspiration
- optional: aspirate step 2: aspirate all (or A uL) (after aspirate step 1), then move tip to Z mm above container, jet dispense empty

optimize further by making your liquid class, alter parameters, like flow rate etc., if possible: make TADM-bands to record, control and evaluate your mixing performance

what do you think?

---

## [Reply #4] Allen Yun (@yhs.allen)
*Posted: 2025-08-08T21:27:02.620Z*

If you require the tips to stay submerged in the liquid, I recommend using the STAR Pipetting Tools library. Example below:

[![image](images/6416_001_d2f79fb788d867fb409c5d4f568809239775e364.png)

image679×149 86.7 KB](images/6416_001_d2f79fb788d867fb409c5d4f568809239775e364.png "image")

  

[![image](images/6416_002_71b9cf4d10ffc39e4aa6ae636f0cbf990009a77a_2_690x312.jpeg)

image1026×465 123 KB](images/6416_002_71b9cf4d10ffc39e4aa6ae636f0cbf990009a77a_2_690x312.jpeg "image")

Likewise for the individual channels, you would use their respective functions:

[![image](images/6416_003_29736b5035d31747497bbe6908c4386fbdaa3c89.png)

image297×141 57.7 KB](images/6416_003_29736b5035d31747497bbe6908c4386fbdaa3c89.png "image")

---

## [Reply #5] Matt Spaziani (@spazianim)
*Posted: 2025-08-11T13:07:56.364Z*

Hey! For what I’m looking for, this is probably my best option. We found that when the tip was removed from the liquid during mixing, it lost “momentum” and was unable to resume at the same rate for several mix cycles. Can you tell me where I can find this library?

---

## [Reply #6] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-08-11T13:38:29.139Z*

It’s part of the STAR Tools Suite, which you can find [here](https://download.hamiltonsupport.com/wl/?id=p2cL2MvA5VjYFegKgeEgGDKWfUxkms0R).

---

## [Reply #7] Matt Spaziani (@spazianim)
*Posted: 2025-08-11T14:47:55.441Z*

Got it. Thank you so much!

---

## [Reply #9] Matt Spaziani (@spazianim)
*Posted: 2025-08-12T15:38:59.903Z*

Hey Eric! I’m realizing that the functions in this are specific for a 96-well CORE head. I am using a 384-well CORE head, although I am using rocket tips. Is there a version of this that works for that?

---

## [Reply #10] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-08-12T16:50:30.180Z*

No, those functions are only for the MPH96, not the 384.

---

## [Reply #11] Matt Spaziani (@spazianim)
*Posted: 2025-08-12T17:33:22.940Z*

Ah, unfortunate. I’ll figure something else out. Thanks!

---
