# Struggling with .x file

- **Topic URL:** https://labautomation.io/t/struggling-with-x-file/6419
- **Topic ID:** 6419
- **Total Posts:** 5

---

## [Question #1] Dominik Buchner (@dominik.b)
*Posted: 2025-08-12T05:11:17.535Z*

Hi there,  
once again I’m struggling with an .x file and hope to get help here as the part was bought directly from Hamilton. I’m missing the multiflex carrier assistant from my installation, but I think there should be a way to build an .x file for the carrier on the picture. Basically, two baseplates for 1 mL tip boxes paired with 3 raised baseplates for 50 µL / 300 µL tipboxes.  

[![WhatsApp Bild 2025-08-12 um 07.08.27_07e80cd9](images/6419_001_76606bca372e52dfadd6a373aa3b844c5fefe54e_2_665x500.jpeg)

WhatsApp Bild 2025-08-12 um 07.08.27\_07e80cd91600×1203 254 KB](images/6419_001_76606bca372e52dfadd6a373aa3b844c5fefe54e_2_665x500.jpeg "WhatsApp Bild 2025-08-12 um 07.08.27_07e80cd9")

Any help would be greatly appreciated ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=14 ":slight_smile:")  
best  
Dominik

---

## [Reply #2] Matthew Smith (@MatthewSmith_Hamilton)
*Posted: 2025-08-13T14:45:13.268Z*

Hi [@dominik.b](/u/dominik.b), I will send you a DM to download this .x file. It doesn’t appear that even with the MFX Carrier Assistant that we have plate locator models with those short bridges.  

[![image](images/6419_001_f6f73bc78e48bb6f8d6695bc1ef691f2cc446bf1.png)

image729×447 31.2 KB](images/6419_001_f6f73bc78e48bb6f8d6695bc1ef691f2cc446bf1.png "image")

  
Matt

---

## [Reply #3] Dominik Buchner (@dominik.b)
*Posted: 2025-08-13T15:40:47.048Z*

Hi Matt,  
thank you very much ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=14 ":slight_smile:") Really usefull!

---

## [Reply #4] Dominik Buchner (@dominik.b)
*Posted: 2025-08-15T05:04:38.472Z*

As a follow up question:  
How are you actually converting the .x files? We tried everything but failed miserably. We have really nice STEP and STL file for the A4S-Sealer from Azenta and thought we could just convert them to .x and import them into VENUS. Could you provide any insight in this?

best  
Dominik

---

## [Reply #5] Matthew Smith (@MatthewSmith_Hamilton)
*Posted: 2025-08-15T14:16:58.015Z*

Hi Dominik,

Certainly! But first, if you are using Venus 6 then the MFX Carrier Assistant does exist in the install. It is just in the new labware editor when you click “create new labware” and then select “microlab STAR/VANTAGE”. See the picture below:  

[![image](images/6419_001_e7778f1ea1da1e6ea72622afa41c5e95a0e300fe_2_690x388.png)

image1280×720 21 KB](images/6419_001_e7778f1ea1da1e6ea72622afa41c5e95a0e300fe_2_690x388.png "image")

  
In your case I created the closest model that I could to what you showed in your image. But I noticed that the legs of the front 3 multiflex positions were considerably shorter than anything available in the MFX Carrier Assistant. After saving the labware I had a .x file to work with.

I then used a software called Blender, but a very specific version: 2.79b. While blender 4.4 is the latest and greatest version, 2.79b is the last known version with a reliable .x import/export function. It may not perfectly import, but it is usually something I can work with. In your model the import had stripped all colors/materials. I fix the model to my liking and export it again as a .x which is what I provided you.

Alternatively, if I make something from scratch I usually make a model in Blender 4.4, export that as an .stl, .3ds, or some other file type, import that into 2.79b, fix anything that needs to be fixed, and then export that as a .x.

Matt

---
