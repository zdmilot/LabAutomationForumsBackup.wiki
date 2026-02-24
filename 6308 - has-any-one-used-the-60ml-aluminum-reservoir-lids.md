# Has any one used the 60mL aluminum reservoir lids?

- **Topic URL:** https://labautomation.io/t/has-any-one-used-the-60ml-aluminum-reservoir-lids/6308
- **Topic ID:** 6308
- **Total Posts:** 9

---

## [Question #1] bowlineknot (@bowlineknot)
*Posted: 2025-07-16T19:15:48.178Z*

Hi all,

Has any one used the 60mL aluminum reservoir lids?  
<https://www.hamiltoncompany.com/consumables/aluminum-reservoir-lids>

Where do you store the lid after removal? Is there a holder/adaptor for the lid when you are pipetting? Or just have a dummy 60mL reservoir to store the lid?

Thanks!

---

## [Reply #2] John (@Kastronaut)
*Posted: 2025-07-17T17:22:34.000Z*

Haven’t used them and based on the description it looks like 1 channel picks it up and removes it before placing/holding it somewhere? Anyone else have experience with them?

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-07-17T17:31:03.176Z*

There is no holder/adapter for the lid. You would just use a dummy/unused reservoir to park it as [@bowlineknot](/u/bowlineknot) suggested.

---

## [Reply #4] Pascal Houtzager (@Pascal)
*Posted: 2025-07-18T01:58:44.294Z*

Hi [@bowlineknot](/u/bowlineknot)

I am using them on my assays to prevent evaporation.

In my assay I have 5 RGT-60 throughs and I have setup one of the other throughs as a parking position. It works great.

If you need any help, just ask.

---

## [Reply #5] bowlineknot (@bowlineknot)
*Posted: 2025-07-21T18:03:53.504Z*

Thanks for the use case info! I was thinking of using them for a light sensitive reagent in combination with the black reservior option.

Do you clean your lids in-between uses or regular schedule?

---

## [Reply #6] Pascal Houtzager (@Pascal)
*Posted: 2025-07-23T01:22:06.888Z*

We cover ethanol with these lids so we do not expect any cleaning to be necessary. However, we enforce a policy on the lab that everything should be clean as possible.

---

## [Reply #7] Cem (@Cem96)
*Posted: 2026-01-16T19:48:49.007Z*

Hey Guys,

im using a carrier of empty reagent containers for parking purposes.

Im struggling with teaching the lid position correctly, the Z-axis is off by approx. 5mm.

Is the standard adjust location method with a probe the right approach?  
In the .lay file everything seems to be in the right place.

Im using a tip pickup command to pick up the lid, is this the intended way?

Maybe one of you has some experience regarding this.

Thanks for any suggestions.  
Cem

---

## [Reply #8] Pascal Houtzager (@Pascal)
*Posted: 2026-01-19T08:31:32.595Z*

Hi [@Cem96](/u/cem96)

Don’t forget you need to install the definition also, otherwise the definition might be there, but not the instruction for the device to recognize it as a tip type. That’s very very important.

Teaching is done by using the teaching needles and then navigate to the top of the gripper point with the teaching needle. From that point on know where X and Y are, but you need to get to Z. Sure you can do this too with th teaching needle to a degree, but I did it by just executing pickups untill it looked fine. That wa 5 minutes of extra work ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=14 ":slight_smile:")

Good luck!

---

## [Reply #9] Cem (@Cem96)
*Posted: 2026-01-19T11:14:45.780Z*

Thanks for your quick answer ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=14 ":slight_smile:") , I’ll try it tomorrow and give some feedback here.

Update: It works now ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=14 ":slight_smile:") teaching x/y with the probe and doing z via Tip pickups did the trick.

---
