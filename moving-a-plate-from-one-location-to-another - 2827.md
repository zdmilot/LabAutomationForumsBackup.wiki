# Moving a plate from one location to another

- **Topic URL:** https://labautomation.io/t/moving-a-plate-from-one-location-to-another/2827
- **Topic ID:** 2827
- **Total Posts:** 14

---

## [Question #1] Nikolay (@Nikolay)
*Posted: 2024-01-24T17:20:56.066Z*

Hello,  
searching throug the forum didn’t return any matches so I wonder if this problem is specific to my software version/installation - however I cannot find a way to program a sequence required for plate transfer by CO-RE Grip. I simply cannot select the carriers or address individual positoins on them. Does anybody know what the problem might be please? The aim is to create a magnetic beads clean-up method so the plate must move to/from the magnet.

---

## [Reply #2] Fernando (@FEPrecedeBio)
*Posted: 2024-01-24T17:37:37.297Z*

[@Nikolay](/u/nikolay) You need a sequence representing the plate the on the deck and a sequence representing the plate on the magnet. Then (at least the way I do it) you can “Get Plate” using the deck sequence and “Place Plate” using the magnet sequence

![image](images/2827_001_8189924eb95ede06281337e85bdb943bd4c474a6.png)

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-24T17:44:16.998Z*

This is correct. I’m not sure which version of software you’re using, but the concept is consistent across revisions. Section 16 of the [programmer’s manual](https://download.hamiltonsupport.com/wl/?id=bkSSGC0z3dWFRImAk1KAD6SDx6SCPPEL) covers this in more detail. The example provided has some complexity using an array of sequences, but that isn’t required and you can define the specific sequences in the step like [@FEPrecedeBio](/u/feprecedebio) detailed.

For transports to work in VENUS, the source and destination labware need to use the same labware definition.

---

## [Reply #4] Nikolay (@Nikolay)
*Posted: 2024-01-26T09:26:07.041Z*

Thank you, both! so in order to move 3 plates from left to right (Rack\_01 → Rack\_02) , I should set up a deck+method like this and just not load any plates on Rack\_02 when setting up the run? CO-RE Grip transport smart step seem to be an easier option than Get+Place combo used by [@FEPrecedeBio](/u/feprecedebio) - is there any reason to avoid it?  

[![image](images/2827_001_dfff0fc4804bff6f290b1bc39e75fafc8d39729c_2_690x436.png)

image1653×1046 85.2 KB](images/2827_001_dfff0fc4804bff6f290b1bc39e75fafc8d39729c_2_690x436.png "image")

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-26T12:58:05.735Z*

Correct. There is no reason to avoid the “gold” step that combines the Get and Place. The single steps just allow for more flexibility in case there are other steps to insert between the Get and Place.

---

## [Reply #6] Nikolay (@Nikolay)
*Posted: 2024-02-05T15:39:14.739Z*

sorry to resurrect this topics but could somebody explain why “OK” is inactive in CO-RE Grip menu? conceptually, it’s no differetn to the screenshot above but Venus just wouldn’t accept this command for some odd reason…  

[![image](images/2827_001_5f120bd7617fe1a61e22d0570835edcc250de2c9_2_559x499.png)

image1189×1062 109 KB](images/2827_001_5f120bd7617fe1a61e22d0570835edcc250de2c9_2_559x499.png "image")

---

## [Reply #7] Nikolay (@Nikolay)
*Posted: 2024-02-05T15:53:08.269Z*

hm, played a bit more with this one … it works with “Nun 96 Fl Lb” plates but not with “Cos 96 PCR” although both look like skirted plate plates on the screenshots. Is there any way to predict which plates are acceptable to CO-RE Grip and which are not? other than by trial and error

---

## [Reply #8] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-02-05T16:35:45.457Z*

Hi [@Nikolay](/u/nikolay) ,

If the labware definition has the segments defined (optional measurement of wall width/height), then these parameters will be automatically filled in. If you use a variable or those segments are not defined, then they will remain blank and need values to be filled in.

![image](images/2827_001_f3417fe5625132d980bffadb91dc399dca328a5f.png)

Fill in the Grip width and open width properties and then the OK button will become re-enabled.

---

## [Reply #9] Nikolay (@Nikolay)
*Posted: 2024-02-06T15:47:56.357Z*

thank you [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) . Looks like a caliper will become my friend for a while ![:smile:](https://labautomation.io/images/emoji/twitter/smile.png?v=12 ":smile:")  

[![starrett-799A6_2](images/2827_001_09ef566441985647fec7cf7c5fa3a79d0bc8229c_2_500x500.jpeg)

starrett-799A6\_21000×1000 63.2 KB](images/2827_001_09ef566441985647fec7cf7c5fa3a79d0bc8229c_2_500x500.jpeg "starrett-799A6_2")

---

## [Reply #10] Nikolay (@Nikolay)
*Posted: 2024-03-14T15:30:50.833Z*

Everything worked fine in the simulation (obviously ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:") ) but in the real world the gripper misses a plate by quite a bit on the Z axis. I’m fairly certaina that the carrier and the plate are defined correctly. I’m not too sure baotu grip width or openning width - but names suggest they should not impact on Z axis position? The Co-Re tool does not go deep enough to grab the plate - the ‘jaws’ are closed above the plate and therefore it does not move. Could anyone advise how to troubleshoot this please? I don’t think that plate or carrier dimensions should change (assuming those are correct) , but is there any other parameter that controls how deep the gripper goes before closing the ‘jaws’ ?

---

## [Reply #11] Gareth Price (@Gareth)
*Posted: 2024-03-14T15:47:51.374Z*

If you are sure the XYZ coords are correct in the layout file, and you’ve verified this using teaching needles, then you could look at the grip height in the grip parameters on the get plate step. Also, make sure you select the correct transport mode.

[![image](images/2827_001_bfe3b8abb1cdcef0b9791e5803fb740b912402f8.png)

image727×189 10.4 KB](images/2827_001_bfe3b8abb1cdcef0b9791e5803fb740b912402f8.png "image")

---

## [Reply #12] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-03-14T16:09:22.190Z*

I recommend checking that you aren’t using a deep well plate carrier on your system as opposed to a microtiter plate carrier. It looks like your system deck layout has a microtiter plate carrier defined which is taller in z than a deep well carrier but otherwise has the same x/y coordinates.

---

## [Reply #13] Nikolay (@Nikolay)
*Posted: 2024-03-15T17:10:28.045Z*

Thank you [@Gareth](/u/gareth) and [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) !  
I managed to sort this out eventually by adjusting “Grip height [mm]” by trial and error. My deck at the start of this topic was just a sandbox enviroment, I reconfigured it later for the actual carriers we have in the lab.

I am susrprized however that this parameter is required at all - I would have thought that Venus automatically calculates this value from the labware definition and deck layout by adding the corresponding heights?

Is manual control of [Grip height] designed to be used for plate movement? or am I using it in a non-intended way?

---

## [Reply #14] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-03-15T17:18:41.564Z*

Yes it is intended that the grip height be specified as there may be many reasons why you need to customize it (to avoid a lid or particular segment in the geometry of the rack, etc.). The general recommendation is to use 3mm for MTP and 13mm for DWP.

As Brandon mentioned previously, if you define all the segments of the rack, then the grip width parameters would automatically be adjusted based on the grip height. But it is not required and you can also set your own grip widths.

---
