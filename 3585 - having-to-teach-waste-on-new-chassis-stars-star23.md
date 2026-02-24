# Having to teach waste on new chassis STARS (STAR23)

- **Topic URL:** https://labautomation.io/t/having-to-teach-waste-on-new-chassis-stars-star23/3585
- **Topic ID:** 3585
- **Total Posts:** 9

---

## [Question #1] colin wehrhan (@cwehrhan)
*Posted: 2024-05-07T19:04:14.804Z*

Hi all,

Was wondering if anyone has a “new” STAR, aka new chassis same STAR, and had to teach the waste position?  

[![image](images/3585_001_f74e9d11845426f5fc33db8cd318c2c7dd7eb9f8_2_690x410.jpeg)

image878×522 72.9 KB](images/3585_001_f74e9d11845426f5fc33db8cd318c2c7dd7eb9f8_2_690x410.jpeg "image")

We have been assured by Hamilton that teaching the waste position is “normal” but on every STAR I have worked on we could just use the standard snap definition for waste. It seems weird to have to teach an in house component with such large tolerances. In real life, the head comes down too close to the left and the back of the chute. Additionally, the bracket around the 96H that comes down on eject is clearly hitting the rim of the waste chute each time (But not enough to cause a z-drive error), which tells us the Z-height is not accurate.

We also noticed that in Venus6 that “Core96ExternalWasteOnExtensionDeck.tml” does not exist, what we use on our Venus4 old STAR’s. There is “Core96ExternalWaste.tml” but this is even further off! Was wondering if other people have run into this issue?

---

## [Reply #3] bowlineknot (@bowlineknot)
*Posted: 2024-05-09T20:24:37.523Z*

A common error I’ve seen is that the waste chute is installed upside down and the z height becomes totally off because of it.

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-05-09T21:12:28.403Z*

Hi Colin,

Sorry to hear about the issues, but I wanted to confirm that the default MPH96 waste definition “Core96ExternalWaste.tml” should work without modification on the new STAR with VENUS 6. This file is located in the following directory:

C:\Program Files (x86)\HAMILTON\LabWare\ML\_STAR\96COREHEAD\

It does eject close to the right side of the chute so we will look into any further optimization.

What we have observed and what [@bowlineknot](/u/bowlineknot) mentions, is that the waste chute can be installed incorrectly resulting in some of the behavior you’re reporting. I have followed up internally to address this, but see below for some images of correct and incorrect setups:

Correct installation:  
![image](images/3585_001_d31f28916c3525651d7447ba9a0702eb4f50f7a4.jpeg)

Incorrect:  
![image](images/3585_002_125b8b33a3c22472a7ad03f7637b4a5318d7ea1b.jpeg)

Incorrect:  
![image](images/3585_003_20be5588ccb9a322ec047e5e01a4fac58ef47d23.jpeg)

I hope this helps! If you’re still seeing issues, let me know and we can figure out what is going on with your specific setups.

-Eric

---

## [Reply #5] colin wehrhan (@cwehrhan)
*Posted: 2024-05-16T16:52:29.059Z*

Hi Eric,

Sorry to get back to you so late!

It turns out our waste was installed upside down (picture2)!

Now we just have the ejection with the right hand side of the chute, which seems odd but something we can live with!

Thanks,  
Colin

---

## [Reply #6] colin wehrhan (@cwehrhan)
*Posted: 2024-05-23T18:50:52.127Z*

Hey Eric,

Do you have measurements for those positions? I believe we are now in position 1 but still clipping on eject of the 96Head tips.

It’s really hard to tell the difference in 1 & 2.

Thanks,  
Colin

---

## [Reply #7] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-05-23T18:56:42.448Z*

Hi Colin,

I recommend reaching out to your local support so they can investigate and correct. Let me know if you need any help getting in contact with them.

If I can procure any measurements in the meantime, I’ll relay them here, but it seems like something else may be going on.

Thanks,

-Eric

---

## [Reply #8] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-05-23T20:58:39.965Z*

It should be 82mm tall if installed properly:

![image](images/3585_001_31f2989d6490370ae68e8cafe4e1b948eaa5afc7.jpeg)

---

## [Reply #9] colin wehrhan (@cwehrhan)
*Posted: 2024-05-23T22:58:35.807Z*

Amazing, yes ours is at 105mm,thanks for the measurement!! So we must be in position 2 now ![:sweat_smile:](https://labautomation.io/images/emoji/twitter/sweat_smile.png?v=12 ":sweat_smile:")

For anyone else:  
We flipped the chute but not the bracket connecting the chute. The connecting bracket almost looks symmetric so it’s easy to miss, but it is not symmetric, one side is shorter!

---

## [Reply #10] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-05-24T12:46:28.621Z*

Excellent. Also, we found the waste definition can be adjusted in the x to center it and come forward by about 10mm. We provided these edits to the development teams for modification to the waste definition that’s included in the base software.

Final coordinates were:

x: -241.2 mm  
y:107.2 mm  
z: 162.5 mm

![image](images/3585_001_8d23a60219345e4823ff82c5602f4bbc50cc7fa4.png)

---
