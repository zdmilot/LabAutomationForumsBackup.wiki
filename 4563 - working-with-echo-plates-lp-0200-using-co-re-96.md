# Working with Echo plates (LP-0200) using CO-RE 96

- **Topic URL:** https://labautomation.io/t/working-with-echo-plates-lp-0200-using-co-re-96/4563
- **Topic ID:** 4563
- **Total Posts:** 10

---

## [Question #1] Oleksandr (@Oleksandr)
*Posted: 2024-09-18T14:40:13.549Z*

Hello ALL,

Have you ever had any experience working with 001-12782 (LP-0200) using **only** CO-RE 96? What tips have you used, liquid classes, carriers anything…?

We did work only with 50μl Standard Tips, because they match the wells when the head goes down into it… This tips are shorter than 300μl Standard Tips and for our needs they’d be more helpful…so we tried 300μl Standard Tips but had no result, because when the tips touched with wells they didn’t match and there was a sound of creaking… I hope you got it ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

I’m just wondering if you’re working with this kinda stuff like this…

Thanks !!!

---

## [Reply #2] Kalpesh Gupta (@Kalpesh)
*Posted: 2024-09-19T02:28:10.185Z*

u can try Slim 300 tips if that is helpful. Also it seems that most likely the plate defiantion is incorrect.

---

## [Reply #3] Oleksandr (@Oleksandr)
*Posted: 2024-09-19T06:58:11.563Z*

We have also Slim 300 tips, they’re more worse than Standard tips.We got plate definition from Hamilton support tho…

---

## [Reply #4] Sorro (@Sorro)
*Posted: 2024-09-19T07:14:31.535Z*

To me, this sounds like a wrong teach point of the labware on the deck. Did you recheck these?

---

## [Reply #5] Oleksandr (@Oleksandr)
*Posted: 2024-09-19T07:43:29.311Z*

I rechecked) and now I show you the photo

[![IMG_5156](images/4563_001_7dff53115cb30765eb842fa125bd3d517fcd8920_2_666x500.jpeg)

IMG\_51561920×1440 212 KB](images/4563_001_7dff53115cb30765eb842fa125bd3d517fcd8920_2_666x500.jpeg "IMG_5156")

  

[![IMG_5157](images/4563_002_f5b5b3231bdb305d61a30e1ccb4d9bc223b3c70a_2_666x500.jpeg)

IMG\_51571920×1440 204 KB](images/4563_002_f5b5b3231bdb305d61a30e1ccb4d9bc223b3c70a_2_666x500.jpeg "IMG_5157")

  
Tips 50  

[![IMG_5158](images/4563_003_996580a90813fb3f5092c2de74daece4e857f599_2_666x500.jpeg)

IMG\_51581920×1440 227 KB](images/4563_003_996580a90813fb3f5092c2de74daece4e857f599_2_666x500.jpeg "IMG_5158")

  

[![IMG_5159](images/4563_004_49c91c90f0f7c84f2e9877403206167a4dce9e09_2_666x500.jpeg)

IMG\_51591920×1440 211 KB](images/4563_004_49c91c90f0f7c84f2e9877403206167a4dce9e09_2_666x500.jpeg "IMG_5159")

  
Tips 300  

[![IMG_5160](images/4563_005_db7e16f9ab11cf525aa11cd94eea35457f702f97_2_666x500.jpeg)

IMG\_51601920×1440 251 KB](images/4563_005_db7e16f9ab11cf525aa11cd94eea35457f702f97_2_666x500.jpeg "IMG_5160")

  

[![IMG_5161](images/4563_006_741057ce82776715d2fcb3bbe1cb29f2ad24f690_2_666x500.jpeg)

IMG\_51611920×1440 226 KB](images/4563_006_741057ce82776715d2fcb3bbe1cb29f2ad24f690_2_666x500.jpeg "IMG_5161")

  
Tips 300 slim

and I send you the file we got from supprot  
[Echo\_384\_COC (1).zip](https://mailenaminenet-my.sharepoint.com/:u:/g/personal/o_olishchuk_enamine_net/EdlvNav4jDtKl6d2hYY437YB3SZ_XSlmBDnY3Db99kMz6g?e=skC87P)

If you’all want I can do the video too.  
Tips 50 look pretty well, Tips 300 are creaking, Tips 300 slim are not recommended to use in 384 well plate at all (It says in Operator’s Manual page 42)

---

## [Reply #6] Sorro (@Sorro)
*Posted: 2024-09-19T08:10:32.278Z*

Oh, now I get where the creaking sound is coming from. It’s some of the larger tips scratching the inner wall of the wells. I initally thought it happened when the tips reached the bottom of the wells.  
Hm, this is tricky, since the tips on the MPH are never aligned perfectly and I guess this is the reason why the slim tips are not recommended in combination with 384 well plates. Sorry for not being more helpful.

---

## [Reply #7] Sorro (@Sorro)
*Posted: 2024-09-19T08:58:58.039Z*

Out of curiosity and if you can share this detail: why do you prefer switching to larger tips anyways?

---

## [Reply #8] Oleksandr (@Oleksandr)
*Posted: 2024-09-19T09:06:52.733Z*

From time to time we work with plates such as Matrix 1.4 or Micronic 1.4 and you can’t reach low volumes using Tips 50, but Tips 300 perfect match the bottom

---

## [Reply #9] Sorro (@Sorro)
*Posted: 2024-09-19T09:18:01.577Z*

Maybe you could use the “Side touch” function:  

[![image](images/4563_001_048d8021a53c60cdf572b9bae8db1b1952c4514f_2_637x500.png)

image804×631 132 KB](images/4563_001_048d8021a53c60cdf572b9bae8db1b1952c4514f_2_637x500.png "image")

You would need to spin down the plate afterwards, but maybe this is a starting point to a solution that works for you?

---

## [Reply #10] Oleksandr (@Oleksandr)
*Posted: 2024-09-19T09:40:24.573Z*

I just did this. The First step is that the tips reach “Touch-off at bottom height” which is for example 2 mm and the Second is the “Side touch”… I tried with 50tips and again it’s perfect… with others I’m scared)

---
