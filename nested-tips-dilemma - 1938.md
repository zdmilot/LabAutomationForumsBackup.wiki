# Nested Tips Dilemma

- **Topic URL:** https://labautomation.io/t/nested-tips-dilemma/1938
- **Topic ID:** 1938
- **Total Posts:** 4

---

## [Question #1] Nat (@Nat)
*Posted: 2023-08-02T19:11:05.922Z*

Hi all,

I recently purchased the 50 µL nested conductive tips and the   
nestable tip rack (NTR) stack landscape carrier (182074) but I have some concerns regarding their utilities.

First, I was wondering if there is a file for the 5x4 stacked version for the 96 CO-RE head, similar to how there is one for the 384 CO-RE head.

![Screen Shot 2023-08-02 at 2.48.47 PM](images/1938_001_9e7562731e94c6d71cec28e7bb4ca5e517d51dba.png)

All I have for the 96 CO-RE head nested tips is the single rack version.

![Screen Shot 2023-08-02 at 2.38.30 PM](images/1938_002_992ef491008f716dfbd75aecb230aa8c7a09a4f1.png)

The reason why I would prefer the 5x4 stacked version is because I would like to place the nested tips next to a framed tip rack (FTR) landscape carrier (182085).

If I was to pick up from a **single** nested tip rack with the 96 CO-RE head, then the head will collide with the FTR carrier. However, this would not be an issue if the head were to pick it from a **stack** of nested tips. Below are the pictures of what I meant. I know there is the solution to leave one trail between the two carriers but that is not an option.

[![stack](images/1938_003_c9d6f7f447d006b446518efcb2af6264945ce2a9_2_281x375.jpeg)

stack1920×2560 362 KB](images/1938_003_c9d6f7f447d006b446518efcb2af6264945ce2a9_2_281x375.jpeg "stack")

  

[![single](images/1938_004_d84d859276c04888c0c0cab0866dd48624921c51_2_333x250.jpeg)

single1920×1440 219 KB](images/1938_004_d84d859276c04888c0c0cab0866dd48624921c51_2_333x250.jpeg "single")

TLDR: Is there is a file for the 5x4 stacked nested tip carrier (50 uL) for for the 96 CO-RE head? If no, then what are some ways to get around that?

Any help is greatly appreciated,

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-08-02T19:55:35.077Z*

[@Nat](/u/nat) - You can drag a single NTR 96 rck onto a site of the carrier base and add stacked labware. You can access this option by right clicking the labware once it is dragged on deck.

[![image](images/1938_001_8e626173dde213221caf0749fcd9894ccff71a9a_2_411x500.png)

image578×702 51.6 KB](images/1938_001_8e626173dde213221caf0749fcd9894ccff71a9a_2_411x500.png "image")

You can either do this for each carrier site or copy and paste the NTR stacks to the other sites. Either way the result will be the same, which is what you are after:

[![image](images/1938_002_f1a4f99604f80a802fc1fbd696e5fa2a0d8bacad_2_301x500.png)

image412×683 79.6 KB](images/1938_002_f1a4f99604f80a802fc1fbd696e5fa2a0d8bacad_2_301x500.png "image")

Thanks.

-Nick

---

## [Reply #3] Nat (@Nat)
*Posted: 2023-08-02T20:17:57.127Z*

Hi Nick,

Thank you so much for the help!

-Nat

---

## [Reply #4] Yass (@Yass)
*Posted: 2023-08-03T06:36:49.373Z*

Hi,

I’m also jumping in the discussion for a little tip that took me way too long to realize at the beginning.

If you need to create a sequence for each tip box of your stack, you can drag and select over a well (instead of clicking on it) and it will take everything that is stacked (on the z axis) to the sequence.

Then you can simply remove the rows that you don’t need from the sequence.

Best,

---
