# Washing cells without disturbing pellet

- **Topic URL:** https://labautomation.io/t/washing-cells-without-disturbing-pellet/4326
- **Topic ID:** 4326
- **Total Posts:** 11

---

## [Question #1] Tom (@TDUB)
*Posted: 2024-08-14T17:54:10.570Z*

Hello!  
We do a lot of spinning and washing of cells on our Hamilton and I’m trying to figure out the best way to aspirate the supernatant after centrifugation. Ideally I could use liquid following but when I do that, the tip often hits the pellet (there is some variability in the volumes so I am overaspirating to make sure the residual volume is the same in all the wells). My workaround has been to create a plate with dead volume about the size of the cell pellet. This works great and I can do liquid following, but now I want to be able to transfer the cells but I can’t get below the dead volume. Although the dead volume works, I am hoping someone has found a better way… Thanks!

---

## [Reply #2] hoai nguyen (@chips-a-hoai)
*Posted: 2024-08-14T20:34:14.762Z*

you can create another labware and use the 2nd labware for cell resuspension.

---

## [Reply #3] Pascal Houtzager (@Pascal)
*Posted: 2024-08-15T10:35:09.352Z*

slow aspiration would help, also use fixed height.

Then move up and to the same again in the same well to remove as much of liquid that might have collected in those 2-3 seconds.

---

## [Reply #4] Tom (@TDUB)
*Posted: 2024-08-15T12:59:59.990Z*

Thank you for the responses. @Pascal-the slow aspiration makes sense and I will test that.  
[@chips-a-hoai](/u/chips-a-hoai) For the 2nd labware, is it possible to change the labware mid-protocol? If so, can you give me a brief how-to?

---

## [Reply #5] hoai nguyen (@chips-a-hoai)
*Posted: 2024-08-15T15:36:08.985Z*

You can just add another labware on top of your existing labware on the deck editor. This will create automatically create another sequence which you can then use.

---

## [Reply #6] Magda (@Magda)
*Posted: 2024-08-16T09:21:58.055Z*

I’d suggest using Virtual Labware Library to adjust the pipetting heights here.  
If you know the height which is the max pipette height for your plate not to disturb the pellet, you could virtually ‘move’ the plate by this height before the washing steps (so the tips don’t go to the very bottom). You’d just need to virtually move it back after the pipetting step.

This option does not require changing the labware definition or adding any additional labware to the deck ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #7] Tom (@TDUB)
*Posted: 2024-08-16T21:57:25.353Z*

Thank you Chips and Magda! I’ll go ahead and try the adding labware on top first since that will be the easiest. The virtual labware sounds like a good option too if that doesn’t work out!

---

## [Reply #8] brt110 (@brt110)
*Posted: 2024-11-07T16:10:44.197Z*

I used to use this library but don’t have it on my current machines - can you advise where one can find and download this?

---

## [Reply #9] Pascal Houtzager (@Pascal)
*Posted: 2024-11-18T09:41:59.843Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) has all libraries shared for LabAutomation, you need to download VirtualLabware\_V2 to make this possible.

---

## [Reply #10] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-11-18T15:29:57.560Z*

Yes, this virtual labware library has been posted to the [Hamilton Libraries](https://download.hamiltonsupport.com/wl/?id=x4h9EWHa4fvXuWnMSqAWYy7wWbUseHLt) shared folder.

You can also set a parameter in the container definition that would prevent the system from ever going past a specified height.

For VENUS five and prior, it’s referred to as Maximum pipetting height:

![image](images/4326_001_cb497d2ae50de69fcf7418d82f6488b7d8ba3e1a.png)

For VENUS six and above, it has been renamed to Dead volume height:

![image](images/4326_002_7d2968c374ee723190de60de240bed8ca5e03537.png)

See below for more details on this parameter:

![image](images/4326_003_52c75d96de3c95695a14c171639e109e79ed2a65.png)

---

## [Reply #11] Shan (@Shan)
*Posted: 2025-03-12T16:56:57.600Z*

Maybe the BluePlate by BlueCatBio is an option - cells are deposited in cellsafe. It is designed to be used in the BlueWasher - but will also work in a ALH.

---
