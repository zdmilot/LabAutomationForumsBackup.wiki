# How to lift reagent container lid (20ml)

- **Topic URL:** https://labautomation.io/t/how-to-lift-reagent-container-lid-20ml/7072
- **Topic ID:** 7072
- **Total Posts:** 3

---

## [Question #1] Hans-Otto (@yunghans)
*Posted: 2026-01-07T13:56:57.848Z*

Hello!

I was wondering if it is possble to use one channel (out of 8) to lift the lid of a RGT20mL Container?  

[![IMG_1447](images/7072_001_b91fce73d508a6447a86616b2e44c19cd9157e19_2_375x500.jpeg)

IMG\_14471920×2560 191 KB](images/7072_001_b91fce73d508a6447a86616b2e44c19cd9157e19_2_375x500.jpeg "IMG_1447")

Furthermore I could not find the 20 mL Container RCK-file, only the 50 mL container (searched the Library here as well).  
Could anyone provide the file or can I use the 50 or 60 mL container?

Also I see that the barcode reader tries to read the barcode at a higher Position than physical possible (because The Carrier is a 5R 60 mL carrier - has anyone got some experience in fixing this?

Best wishes  
Hans-Otto

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2026-01-07T17:33:49.349Z*

See post below for a link to the labware (trough and lid).

![](images/7072_001_1720_2.png)
[20mL trough labware definition- Hamilton](https://labautomation.io/t/20ml-trough-labware-definition-hamilton/3749/4) [Hamilton (Venus)](/c/hamilton-venus/7)

> Hi all,
> Sorry for the delay as I was out of office, but the installer for the new 20mL trough reservoir has been added to the Labware folder mentioned above. See [here](https://download.hamiltonsupport.com/wl/?id=MskDWEm1d0ddtrEnCpPEN9YOXOqj2Ijz) for a direct link.
> Thank you!
> -Eric

Yes, the CO-RE interface on the lid allows for pickup with the standard 1mL channels. One would use the Tip Pickup function, adjusting the channel pattern accordingly. The lid can be parked on an adjacent unlidded 20mL trough.

The trough itself is too short for the 1D autoload. For newer systems equipped with a 2D autoload and running VENUS 6, the labware properties could be modified so it can be read:

[![image](images/7072_002_f836b0fd304e4c163ae876567d5a4cd354c11658.png)

image383×250 2.61 KB](images/7072_002_f836b0fd304e4c163ae876567d5a4cd354c11658.png "image")

Best regards,

Eric

---

## [Reply #3] Hans-Otto (@yunghans)
*Posted: 2026-01-14T22:11:28.292Z*

Works perfectly by the way - thank you so much. ![:blush:](https://labautomation.io/images/emoji/twitter/blush.png?v=14 ":blush:")

Watching the robot fells like experiencing a symphony by the way - so many small parts working together - I am still amazed every time! ![:robot:](https://labautomation.io/images/emoji/twitter/robot.png?v=14 ":robot:") ![:musical_notes:](https://labautomation.io/images/emoji/twitter/musical_notes.png?v=14 ":musical_notes:")

---
