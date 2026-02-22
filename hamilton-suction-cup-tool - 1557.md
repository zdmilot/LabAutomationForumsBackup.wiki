# Hamilton Suction Cup Tool

- **Topic URL:** https://labautomation.io/t/hamilton-suction-cup-tool/1557
- **Topic ID:** 1557
- **Total Posts:** 8

---

## [Question #1] Rasmus Bøker Christensen (@RasmusChristensen)
*Posted: 2023-05-23T11:01:27.975Z*

Hi all,

I’ve recently ordered and recieved a Suction Cup Tool (Ref #188227), in order to move lids and tubes around the deck.

Do I need a special libary installed to my Venus - in order to control the suction cup.? I can’t seem to find any guides on how to get this to work.

//Rasmus

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-05-23T12:18:29.669Z*

See below for details!

## Description

The CO-RE Suction Tool allows on-deck transportation of smaller, lightweight labware. The tool is picked up by a CO-RE 1000μL channel. The plunger drive generates a negative pressure (vacuum) on the surface of clean, flat labware objects. Compatible labware includes petri dish lids, microcentrifuge flip tubes, microscope slides, cover slides, etc. This tool can also be used to move closed Hamilton FlipTubes.

## Device Details

The device is housed in an insert that can be placed on the deck in suitable tip or tube positions that are accessible by the 1000μL channel. Only one tool/one channel can be used at a time.

![Suction_withHolder.JPG](images/1557_001_Suction_withHolder.JPG) ​![Suction_withHolderCombined2.JPG](images/1557_002_Suction_withHolderCombined2.JPG)  
​

## Device Setup

The CO-RE Suction Tool can be placed in a variety of locations on the system. The most common setup is on the waste bar where the maintenance needles are located. The seventh and eighth maintenance needle would have to be removed in order to make room for the Suction Tool. Alternatively, it could be placed in any position on a 32-position sample carrier.

![Suction_onWaste.JPG](images/1557_003_Suction_onWaste.JPG)![Suction_onCarrier.JPG](images/1557_004_Suction_onCarrier.JPG)

Please note that it is not recommended to place the tool in the position for a 5mL maintenance needle. The site allows for too much play and may not be a robust solution for pickup and dropoff of the tool.

## Software Installation

There is no additional software needed to use the CO-RE Suction Tool. The tool can be implemented using normal Tip Pickup and Aspirate commands and a custom liquid class. Using an Aspirate command allows for the option of using a Touch Off function to confirm the height of the labware. The use of Move functions in the z-axis allow for safe transport of labware. Any channel can be utilized to use the tool.

​An hsl library is also available, which is called the VacToolLib. This library allows for a handful of commonly used functions to transfer lids and eject the tool. It also has built-in error handling for when it does not detect that it picked up labware. However, it does not have a help file and is limited to using channel 1 for all transport steps.

Refer to the [device example method](https://download.hamiltonsupport.com/wl/?id=4IzmZFkpZ6p59lNt4de6VDNZHEcN7odb) that demonstrates how to use the tool to transport multiple types of labware. The method uses both the custom library and standard Tip Pickup and Aspirate steps to perform the CO-RE Suction Tool actions. Oftentimes, it might be necessary to teach the labware at lower z-height positions in order to secure the tool properly on the labware. This adjustment may be made to the labware’s position on the system deck or via a library such as the virtual labware library to temporarily increase or lower the z-height during the transfer step.

Note: You will have to edit the ML\_STARType​.cfg file to make the tip type 18 “Vacuum Suction Tool” ​Visibility Flag set to -1 (for visible). This allows the tool to be seen as a Tip Type in the Liquid Class Editor and in the Aspirate step. ​

**Warning**: Editing the ML\_STARType.cfg file will invalidate its checksum, resulting in errors when using Checksum Verification. In order to correct the checksum, disable Checksum Verification in the System Configuration Editor, edit and save the MLSTARType.cfg file, run/simulate a method to generate a new checksum, then re-enable Checksum Verification.

## Labware

Labware definitions for the CO-RE Suction tool on the waste bar and in a sample carrier can be found [here](https://download.hamiltonsupport.com/wl/?id=ufDH3jU2oLFiGQ5DAMgK5ohO9kFD39eP). In regards to labware that can be transported, the tool has been used successfully with petri dish lids, micro-centrifuge tubes, and microscope slides. The larger the labware, the more difficult it can be to securely and safely transport it around the system deck. For example, a lid for a 96-well plate may be picked up by the Suction Tool, but may not be well balanced which leads to improper transports. It is recommended to utilize other transport tools for such labware.

![Suction_Slide.jpg](images/1557_005_Suction_Slide.jpg)

## Labware Properties

​The CO-RE Suction Tool labware must have the added labware specific properties to allow pickup and eject of the tool:

![image](images/1557_006_dee679f84405b5624d9c71cc548655dd8a1772f9.png)

---

## [Reply #3] Rasmus Bøker Christensen (@RasmusChristensen)
*Posted: 2023-05-24T06:12:01.195Z*

Hi Eric,

Thanks a lot for the extensive guide and help. This will definitely get me going.  
For the Labware Properties, you write that the labware must have specific properties to allow pickup and ejection of the tool and there is a picture attached.  
Unfortunately the picture is corrupt and I can’t see the properties. Could I please have you send the properties in another format.?

//Rasmus

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-05-24T13:32:51.799Z*

Incase you can still not view the image, see the copy below:

[![image](images/1557_001_427bb0cf0dfed265e8ced89964fc0cb8860ddecc_2_517x362.png)

image751×526 73 KB](images/1557_001_427bb0cf0dfed265e8ced89964fc0cb8860ddecc_2_517x362.png "image")

-Nick

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-05-24T20:01:35.068Z*

Not sure what the issue was because I could see the image on my end, but I went ahead and I attached a different image and updated the post. Please note that this is just for reference as the labware definitions I posted should have these properties already set.

---

## [Reply #6] Eli Fine (@Eli.Fine)
*Posted: 2024-01-12T22:17:55.769Z*

Hello Eric & Nick,

Do you have any guidance on how much weight can be picked up by the tool?

Has anyone ever attempted to load multiple channels with suction tools to pick up heavier objects (I know the Z axis movements would need to be kept in sync). Thanks!

---

## [Reply #7] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-15T15:59:17.289Z*

Hi Eli,

I’m not aware of any specifications on weight so we’d have to investigate more, but the general recommendation is that this tool is reserved for lighter labware that aren’t compatible with the CO-RE Grippers or other transport solutions. I’ve only used it for lids, tubes, and slides and only with one channel at a time:

[![image](images/1557_001_9e6f6dcb2fba0de8b5b5f8c4829fd68957ebe379_2_690x210.jpeg)

image864×264 58.4 KB](images/1557_001_9e6f6dcb2fba0de8b5b5f8c4829fd68957ebe379_2_690x210.jpeg "image")

We’ll update the thread if we find out more info and use cases.

-Eric

---

## [Reply #8] cdm (@cdm)
*Posted: 2024-06-14T16:46:16.637Z*

Will this suction cap tool work on an the Hamilton barcoded storage tubes (0.3 ml size)? The brochure talks about needing a flat surface, the hamilton tubes are only flat on the edges of the lid.

---
