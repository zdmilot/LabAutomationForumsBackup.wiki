# iSWAP: how to remove waste block and access external equipment on both sides of robot?

- **Topic URL:** https://labautomation.io/t/iswap-how-to-remove-waste-block-and-access-external-equipment-on-both-sides-of-robot/891
- **Topic ID:** 891
- **Total Posts:** 4

---

## [Question #1] Ben (@ben)
*Posted: 2022-12-30T02:14:27.722Z*

Deck:  

[![er_1](images/891_001_3ce7aed79607f6d75b3dabcd922c957278ecf67e_2_690x417.png)

er\_12268×1372 252 KB](images/891_001_3ce7aed79607f6d75b3dabcd922c957278ecf67e_2_690x417.png "er_1")

  
Note the waste block tip disposal location still in the layfile. This perhaps is required to prevent run control from erroring, unable to find a position for waste sequences.

Does anyone know how to do this in VENUS? Hamilton run control errors no matter how I hack together a solution:  

[![er_0](images/891_002_acb4376a3cea3f96400acbfe06be03146b8c9438_2_690x299.png)

er\_02514×1090 153 KB](images/891_002_acb4376a3cea3f96400acbfe06be03146b8c9438_2_690x299.png "er_0")

```
An error occurred while running Vector.
The error description is:
No solution to transport the labware.
(0x28 - 0x1 - 0x81d)
```

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-12-30T15:00:08.365Z*

[@ben](/u/ben) - This question seems to have a couple different components embedded so I am splitting the response into two parts (directly below this post).

Hope this helps!

-Nick

---

## [Reply #3] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-12-30T15:00:28.254Z*

Edited as I misinterpreted the question - but keeping some additional details for others who may encounter this post

**Default waste sequences**  
VENUS includes ‘special’ labware racks with labware properties that help manage default waste locations for channels and MPH. Selecting ‘default waste’ as a convenience for tip ejects is another way of referencing specific sequences/labware racks that exist on deck, for the steps that support default waste selection. If your deck did not contain the default tip rack waste labware for the gandry components your system is configured with, you would receive an error during analysis, as these are required for each component that could use one on your system.

![image](images/891_001_1a0ba91117a5af88ac6b09e0f9312b373bb69a41.png)

The reason is because, in the instance the system needs to initialize after a powercycle, and detects the presence of tips remaining on a pipetting device, it is programmed into the firmware for the system to discard the tips before proceeding. During the initialization step, the default locations are the only way to know where on deck to eject, as sequences are not passed into the command. For MPH firmware, it will ‘eject’ to default waste regardless during init.

Regarding default waste labware properties, selecting default waste for tip eject -  
![image](images/891_002_9a646f0017afe1499bea807eaa05d64d12043d0a.png)

will direct the system towards this deck labware, as it has labware properties that designate it as the channel tip waste location.  

[![image](images/891_003_a08815351e0db247b353a20407b52a604d9d839a_2_690x391.png)

image1097×623 59 KB](images/891_003_a08815351e0db247b353a20407b52a604d9d839a_2_690x391.png "image")

If this deck labware did not exist, you couldn’t run the method. While can opt to use any custom waste sequence you want, and choose not to use these, they can be convenient when programming in multi layer architecture, as you would not need to pass in a waste sequence as an additional parameter to lower level functions that use it, or maintain it as a separate global sequence.

Typically, default waste modes for sequence designation are only used for tips being ejected off of a pipetting device (channels, MPH96 and MPH384). For waste racks - whether they are spent multiwell plates or empty tip racks going to a waste or designated waste carrier, their waste locations must be defined on deck, taught for intended coordinates and handled programmatically as any other sequence for a get/place plate command.

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-12-30T15:00:46.213Z*

**iSWAP transports**  
There can be many reasons that an attempted iSWAP rack transport can be improperly configured and result in error. Here are some common ones:

- Unreachable source or destination labware (out of system access or calibrated coordinates)
- Mismatched rack labware definitions for source and destination.
- Requested iSWAP approach orientation for a particular rack position can’t be done due to channels obfuscating access for requested orientation (more common for plates at the front of the deck).
- Incompatible plate orientations (source or destination rack may need to be rotated 180 degrees to be compatible with iSWAP articulation for requested plate and iSWAP approach orientations).
- Misuse of complex movements.

From the trace file screen grab, it appears you are using gold steps. For iSWAP transports, I highly recommend eating the additional line of VENUS and using single steps for get plate and place plate. When troubleshooting an erroneous transport, this will help to deconvolute which labware/transport the system is having an issue with.

Additionally, it is difficult to tell if the off-deck rack positions on your deck layout are within access for the iSWAP on either side of your deck. They would certainly require complex movement for full extension of the iSWAP. My recommendation would be to teach the deck locations of the racks using an rack from the deck location you intend to transport from in your method, taking note of the parameters that allowed for successful teaching. This process is often the key to properly configuring compatible runtime transports, and ensures clean handoffs.

This applies to any on deck off deck iSWAP transport, whether the rack is heading towards a waste, carrier position, or integrated device. The STAR does not care or have different rules for waste racks.

---
