# Tip Box Carrier

- **Topic URL:** https://labautomation.io/t/tip-box-carrier/1368
- **Topic ID:** 1368
- **Total Posts:** 23

---

## [Question #1] Dominik Buchner (@dominik.b)
*Posted: 2023-04-11T13:11:45.943Z*

Hi there,  
I’m not sure if this is the right subforum so please feel free to move this topic if it’s not.  
I’m planing on using the new hamilton tip boxes as shown in the picture:  

[![IMG20230411150459](images/1368_001_6ffbecb073ae323c65601de77aa578c5173ea74f_2_664x500.jpeg)

IMG202304111504591920×1444 329 KB](images/1368_001_6ffbecb073ae323c65601de77aa578c5173ea74f_2_664x500.jpeg "IMG20230411150459")

The problem is: They cannot be placed on a deepwell carrier since this violates the traverse height. So I think I have to place them on a multiflex carrier which only has 4 positions im my case. So am I right in the asumption that if I wanted to use 4 (or 5) of those boxes (either 300 or 1000 uL) I’d need 2 multiflex carriers, one with medium height segments, and one with low segments for the 1000 uL boxes?  
Is there such a carrier with 5 positions? I’d prefer not to waste the space.  
Or is there a better workaround for my problem?

best  
Dominik

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-04-11T16:34:37.022Z*

[@dominik.b](/u/dominik.b) - Due to atypical labware transportation considerations unique to the tip boxes, extra space is required between each tip box labware carrier site, which is why they don’t nest as densely as normal.

Regarding heights, generally speaking it is best practice to have the top of all labware on deck be flush/aligned at the same z height. When the top of a needed rack is lower that adjacent labware, you could have access or collision considerations when using the MPH, IPG or track gripper to access the labware. Again, this isn’t required in 100% of situations, but this is one of the primary reasons why carrier and MFX module heights vary, as they are tailored to their compatible/intended labware at consistent height.

For the tip boxes, you will want them all at the same height if using the IPG for transport or if using the MPH for the shorter height boxes (50 and 300), which is why those MFX sites contain appropriately sized risers. The 1mL boxes are so tall that they reside directly on a plate locator (fixed directly to the carrier base) without the need for risers.

If it weren’t for the need to transport these tip boxes, they could nest at 5 per carrier, but if that were the case you would want to use standard wafers and tip carriers.

-Nick

---

## [Reply #3] Dominik Buchner (@dominik.b)
*Posted: 2023-04-11T16:49:26.368Z*

Hi Nick,  
thanks for the quick reply. I talked to my sales rep and he offered me a carrier with 5 racks as I don’t need to transport them but still want to have physically separated tips per plate which I can reuse without the risk of cross-contamination. Now I’ll have one carrier for the 1000 uL boxes (which will carry 4 boxes) and one for the 50/300 uL boxes (which will carry up to five).

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-04-11T17:06:19.087Z*

Ah ok that makes sense and simplifies things.

-Nick

---

## [Reply #5] Matt Newsom (@mnewsom)
*Posted: 2023-04-21T15:21:19.673Z*

Could we get the tip box labware definitions uploaded to the file repository?

I saw the 4-spot carrier for the 1mL tips but nothing for the boxes themselves. Does a snappable definition exist or is it just something I should make up ad-hoc if I need it?

---

## [Reply #6] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-04-21T16:07:37.430Z*

They have been uploaded [here](https://download.hamiltonsupport.com/wl/?id=HBKkwRoxBAKOVEl8dfLq65m5ZABzUanf)!

---

## [Reply #7] Matt Newsom (@mnewsom)
*Posted: 2023-04-21T16:19:59.596Z*

Thanks so much!

---

## [Reply #8] Kalpesh Gupta (@Kalpesh)
*Posted: 2023-04-22T02:46:08.105Z*

Please let me know if anyone have any specific questions, as we are using the 5 carrier position for low profile, mid profile. Also [@mnewsom](/u/mnewsom) : we have all of there defiantions ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #9] Dominik Buchner (@dominik.b)
*Posted: 2023-05-22T12:37:02.866Z*

So, the Carriers arrived, still I’m missing the definition. Are there official templates for these including those neat 3d models or shall I just use the 1 mL and 50/300 uL base and adjust / teach them according to my needs?

[![image](images/1368_001_a8e36d927c93f453bf54a720c0f972d1c12f2536_2_281x500.jpeg)

image1080×1920 219 KB](images/1368_001_a8e36d927c93f453bf54a720c0f972d1c12f2536_2_281x500.jpeg "image")

best  
Dominik

---

## [Reply #10] Kalpesh Gupta (@Kalpesh)
*Posted: 2023-05-26T01:31:01.071Z*

[@dominik.b](/u/dominik.b) there are proper labware definations for these. [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) : cna u pass some if not i can try to upload

---

## [Reply #11] Dominik Buchner (@dominik.b)
*Posted: 2023-05-26T04:01:20.413Z*

Thanks, Kalpesh,  
I already fixed / teached it myself ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #13] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-05-26T13:28:08.745Z*

Sorry, all. I thought what I posted included all the definitions, but I see that they’re only the 4 position ones (which are needed if you are doing any transports). Let me follow up and collect the 5 position ones.

---

## [Reply #14] Bradley Bare (@BirdBare)
*Posted: 2023-06-11T20:12:50.030Z*

Curious… Why is it best practice to have the top of all labware at the same z height?

---

## [Reply #15] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-06-12T13:33:09.229Z*

If a rack is seated on deck in a manner that allows the top of neighboring racks to sit a higher Z (ex. MTP on a DWP carrier next to a DWP on a DWP carrier) then you can have potential access/collision considerations when moving the lower plate with a gripper or arm. When attempting to pick up the lower plate, the wrist, elbow or shoulder of the gripper may come into contact with the top of a taller neighboring plate when approaching the shorter plate. If the top surfaces of the neighboring plates are flush to the same Z, then this is of no concern.

Similar considerations apply if using the MPH for shifted pipetting of partial racks (rows or columns), or if using the MPH to access a rack at very low Z, where there may be other labware at higher Z behind the rack the MPH is attempting to access.

Finally, non-uniform Z heights of plates may also result in autoload scanning issues (for STAR) if plate barcodes are in unexpected locations. Of course, this in not an issues if using a Cognex scanner.

The above considerations are not required in all situations, but ensuring uniform labware top Z height is the best way to future proof your deck as method requirements evolve over time, and avoid unnecessary hurdles when developing your method.

-Nick

---

## [Reply #16] Bradley Bare (@BirdBare)
*Posted: 2023-06-12T15:47:50.747Z*

Thank you! Super helpful

---

## [Reply #17] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-06-20T20:48:00.328Z*

Apologies for the delay but tip box definitions for 4 and 5 position carriers have been posted [here](https://download.hamiltonsupport.com/wl/?id=Cvd2hpkLuiP4duVNXNAO0sYS1h7oTOFL). Updated 3D models included!

[![image](images/1368_001_a3bf96adea7b4d5d80204f449fd4b0d33b35d4c3_2_690x449.jpeg)

image1060×691 98.5 KB](images/1368_001_a3bf96adea7b4d5d80204f449fd4b0d33b35d4c3_2_690x449.jpeg "image")

---

## [Reply #18] Bradley Bare (@BirdBare)
*Posted: 2023-07-07T02:17:50.408Z*

Are you allowed to share the .stl or .step file so I can 3D print these boxes?

---

## [Reply #19] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-07-07T14:40:01.227Z*

I’m sorry, but it is against our policy to share such files externally.

---

## [Reply #20] Bradley Bare (@BirdBare)
*Posted: 2023-07-08T13:23:19.436Z*

It was worth a try! Thanks ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #21] John (@Kastronaut)
*Posted: 2023-08-18T21:18:20.458Z*

Hi Eric,

When using these labware definitions, the lids don’t actually “link” to the top of the tip boxes as expected. They “link” to the carrier itself, do you have any remedies for this to link to the top of the tip box instead?

---

## [Reply #22] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-08-21T13:22:55.271Z*

For any labware which may have an associated lid/cover defined, the lid is included with the rack when adding to the deck by enabling the ‘Include cover’ checkbox in the deck editor:

[![image](images/1368_001_9686ebd11dadcb40614503d428ce09ee0ecf0c48_2_690x185.png)

image940×253 21.7 KB](images/1368_001_9686ebd11dadcb40614503d428ce09ee0ecf0c48_2_690x185.png "image")

The separate .lid definition should only be added to sites that would only have a lid present, such as a park position.

Thanks.

-Nick

---

## [Reply #23] VantageHandler (@VantageHandler)
*Posted: 2025-07-14T13:33:56.781Z*

Hey Nick, you mentioned the MPH accessing very low Z heights might cause issues with adjacent labware at higher Z, but I’m just curious what the minimum Z-height is that is accessible to the MPH if no collision considerations existed.

For example, is it possible to pick up tips from a 300 uL tip box sitting on a 1000 uL baseplate, assuming all labware in that area are at the same height?

---

## [Reply #24] Nick Healy (@NickHealy_Hamilton)
*Posted: 2025-07-14T16:03:23.553Z*

Unfortunately, the Z position for collar bearing during tip pickup from 300/50uL tip boxes on a 1mL tip box locator will be just below the southern most limit of the Z drive.

The lowest the stop discs of MPH96 can reach is just over 80mm, which is slightly above where it would need to perform the tip pickup.

You would need to use an alternative carrier or MFX locator that would raise the boxes a few mm to perform what you are requesting.

Thanks.

-Nick

---
