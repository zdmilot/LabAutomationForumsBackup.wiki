# 24-Column reservoir definition

- **Topic URL:** https://labautomation.io/t/24-column-reservoir-definition/3532
- **Topic ID:** 3532
- **Total Posts:** 9

---

## [Question #1] Dominik Buchner (@dominik.b)
*Posted: 2024-04-25T16:47:34.084Z*

Hi there,  
Once again I’m struggling with VENUS. I’m trying to define a 24 channel reservoir such as this one:  

[![image](images/3532_001_d1a6f144e1a04d468b341ce3f2ae8e7148009294_2_652x500.png)

image888×680 24.2 KB](images/3532_001_d1a6f144e1a04d468b341ce3f2ae8e7148009294_2_652x500.png "image")

The plan is to prepare PCR mastermix in it. So far I prepare the mastermix in tubes, but this makes pipetting longer, since I can only access the tube with one tip at a time. From what I see in the labware editor I probably have to define this reservoir as a 384 well plate, and then somehow connect specific containers. However, there’s only the option to connect all containers or keep them seperate. Or do I just define it as a 384-well plate with overlapping containers?

Any help would be really appreciated!

best  
Dominik

---

## [Reply #2] John (@Kastronaut)
*Posted: 2024-04-25T17:04:22.823Z*

Hi Dominik,

I’ll try my hand at this - do you have a standard 12 column trough anywhere? If so, could you update those sites to be “24” instead of “12” and change the dimensions shown in the screenshot as needed?

Let me know if you don’t have this definition - it’s an off-the-shelf not proprietary one.  

[![image](images/3532_001_19d7ae4a28673d82ecf0b122d9c342169a98ab4b_2_690x337.png)

image1555×761 38.5 KB](images/3532_001_19d7ae4a28673d82ecf0b122d9c342169a98ab4b_2_690x337.png "image")

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-04-25T17:16:26.226Z*

[@Kastronaut](/u/kastronaut) has the right approach. Check out this thread for a 12-column example which could be further modified for 24-column. I’ll also follow up internally to see if anyone on the Hamilton team has authored this labware - I see one example but it doesn’t use this approach that has connected wells per trough.

![](images/3532_001_48.png)
[12 Column Plate-based Reservoir for solution prep question [Resolved]](https://labautomation.io/t/12-column-plate-based-reservoir-for-solution-prep-question-resolved/2634) [Hamilton (Venus)](/c/hamilton-venus/7)

> So im trying to bulk prepare solutions using a 12C reservoir where each column is separated into it’s own trough. I’d like for all eight channels to be able to dispense into the column at the same time and for each column to be tracked as a separate connected container on the same labware.
> This way I can use all eight channels to prepare 10+ mL of a solution and aspirate and aliquot with the same steps. I saw there is a 12C\_P labware, but it only has 24 positions and the 96-position trough trea…

---

## [Reply #4] Dominik Buchner (@dominik.b)
*Posted: 2024-04-26T04:19:18.823Z*

Thank you both for the input, I’ll test this once I’m back in the lab ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #5] Dominik Buchner (@dominik.b)
*Posted: 2024-04-27T06:30:07.054Z*

€: It worked perfectly!

---

## [Reply #6] Nat (@Nat)
*Posted: 2026-01-05T16:51:22.039Z*

Hi [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)

Apologies for bumping this up as this is relevant. On that note, is it possible to modify the 12 column to a 4 column reservoir like these [ones](https://ecatalog.corning.com/life-sciences/b2c/US/en/Genomics-%2526-Molecular-Biology/Automation-Consumables/Automation-Reservoirs/Axygen%25C2%25AE-Reagent-Reservoirs-%2528ANSI-SLAS-Footprint%2529/p/RES-MW4-HP). I tried modifying the container, rack, and template files to account for the differences in the number of site and width of each site (as it’s quite wider), but VENUS did not like my modification when I tried placing it on the deck (or off the deck before moving it to the deck). There is a good chance that I am missing something or maybe edit something that I should not modify, but I am out of ideas right now.

Thank you

---

## [Reply #8] John (@Kastronaut)
*Posted: 2026-01-05T17:44:01.307Z*

Are you having issues with the labware “snapping” back into place? Is this a .tml or .rck?

---

## [Reply #9] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2026-01-05T17:53:03.437Z*

For some reason, I can’t find a specific Axygen labware definition in my database, but I have uploaded a similar-ish [E&K 4-column reservoir](https://download.hamiltonsupport.com/wl/?id=gAobXB3QCldRggheMYg7Ryhj38RIE0CY) that you could modify.

[![image](images/3532_001_47ea018101d49ebeb0791d4b10bc0177836f4584_2_345x238.jpeg)

image936×647 29.6 KB](images/3532_001_47ea018101d49ebeb0791d4b10bc0177836f4584_2_345x238.jpeg "image")

I’ll check to see if anyone on the Hamilton team may have defined the Axygen one and will upload it if available!

FYI, for racks or templates to snap onto a site on a plate carrier, the outer dimensions must be the same as the site. By default, this is 127mm x 86mm.

---

## [Reply #10] Nat (@Nat)
*Posted: 2026-01-05T20:31:04.372Z*

Hi [@Kastronaut](/u/kastronaut)

I’m trying to snap the .tml on the deck. Of course, I followed the trick of placing the .tml outside the deck before dragging it in, but I get this error when I first place it outside the deck:

[![Screenshot 2026-01-05 at 11.45.32 AM](images/3532_001_9ae377faa42cd36701251072f3f3b1e1c010d4e4.png)

Screenshot 2026-01-05 at 11.45.32 AM726×406 77.8 KB](images/3532_001_9ae377faa42cd36701251072f3f3b1e1c010d4e4.png "Screenshot 2026-01-05 at 11.45.32 AM")

Even when I then drag the .tml to a deck position, it snaps but I cannot select any position as the .tml is completely blank on screen. I tried snapping a .ctr onto that template on the deck, thinking it needed some, but it was not snapping at all, and the well position in the container is selectable. So, I figure I modified something wrong to make it act like this. I can troubleshoot further when I have time.

---
