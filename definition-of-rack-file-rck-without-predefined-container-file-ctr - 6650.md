# Definition of rack file (.rck) without predefined container file (.ctr)

- **Topic URL:** https://labautomation.io/t/definition-of-rack-file-rck-without-predefined-container-file-ctr/6650
- **Topic ID:** 6650
- **Total Posts:** 7

---

## [Question #1] Manuel (@Manuel)
*Posted: 2025-09-30T11:26:08.011Z*

Hello there,

Since I only add the rack and container files to the deck at runtime, I would like to create the rack file without predefined containers. When I save the rack file, I get the following error, but the file is saved anyway.  

[![image](images/6650_001_9da63ca1ec7cc1d1afafc5c865819c1a617cccf0_2_690x435.png)

image1079×681 37.6 KB](images/6650_001_9da63ca1ec7cc1d1afafc5c865819c1a617cccf0_2_690x435.png "image")

When I start my method, the rack file and the loaded containers are added to the deck without any problems. All containers are used without errors. However, after completing the method, I get the following error.  

[![image](images/6650_002_0ecfb1877b93c802aa212dd3390cda65b9ae9a8e_2_690x212.jpeg)

image898×277 110 KB](images/6650_002_0ecfb1877b93c802aa212dd3390cda65b9ae9a8e_2_690x212.jpeg "image")

I am pretty sure that the error comes from the rack file, as no error occurs when I use a rack file with predefined containers.

Is there a way to create rack files without predefined containers, or to suppress the error?

Thanks for your help!  
Kind regards Manuel

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-09-30T13:36:13.100Z*

Hi [@Manuel](/u/manuel),

In one of the earlier prompts during the Edit Labware Definition wizard, there is a checkbox that toggles whether to “Load Rack with Containers”, see below. This box is checked by default. Unchecking this box will skip the final prompt displayed in your first image, which should prevent the two errors from popping up.

[![{072BEE38-BF38-476D-A752-157C2F8B784A}](images/6650_001_6fcfeb815cfdebfd76bd5d32c8fb49ac072fd9a3.png)

{072BEE38-BF38-476D-A752-157C2F8B784A}503×237 6.12 KB](images/6650_001_6fcfeb815cfdebfd76bd5d32c8fb49ac072fd9a3.png "{072BEE38-BF38-476D-A752-157C2F8B784A}")

Thank you,  
Dan

---

## [Reply #3] Manuel (@Manuel)
*Posted: 2025-09-30T14:33:35.761Z*

Thank you very much, Dan ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=14 ":slight_smile:")

---

## [Reply #4] Manuel (@Manuel)
*Posted: 2025-10-29T10:34:39.239Z*

[@DanHartman\_Hamilton](/u/danhartman_hamilton)  
I managed to create the rack without predefined containers.

I tried to add containers at runtime using the “DevAddContainerToRack” of HSLDevLib library. But the return of the function is 0. The description says “Replaces a container on a rectangular pre-loaded rack.”  
Does “replace” mean that there must be a predefined container that can be replaced?

Are there other options to add containers to specific positions on an empty rack?  
Using “DevAddLabware” I can’t specify the Position, and using the coordinates does not seem that easy.

![image](images/6650_001_068010070106bc8f602c4f4406e29296c6aec3f8.png)

[![image](images/6650_002_9d8490e3917631856729830565844c21fcf08d47.png)

image683×484 16.6 KB](images/6650_002_9d8490e3917631856729830565844c21fcf08d47.png "image")

Regards  
-Manuel

---

## [Reply #5] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-10-29T14:31:47.466Z*

Hi [@Manuel](/u/manuel) ,

**DevAddContainerToRack** does add the container to the labware, however it doesn’t adjust some of the internal labware properties that are set when a labware is marked as “container less”. This means when pipetting, the aspiration/dispense step isn’t seeing the necessary properties and throws the error that there is no container.

Our recommendation would be to use a standard labware that has the container pre-loaded and either swap all of the positions with the desired container or to swap only the containers that differ from what is currently loaded.

You could make a sample tube carrier that has a dummy container in it with a 0,0,10 X,Y,Z offset to mimic an empty tube rack. 10 mm is the height from the deck to the bottom of the carrier, so it mimics the base of the inside of the carrier.

---

## [Reply #6] Manuel (@Manuel)
*Posted: 2025-11-09T13:07:36.773Z*

Great. Now its working as intended.

I have a followup question regarding the properties of a template file.  
Is it possible to query the z-offset of a site? I tried using the “GetTemplateOrigin1/2” of the LabwarePropertyQuery library, but i only get the offset of the template itselfe (in my case 100).

Regards  
Manuel

---

## [Reply #7] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-11-10T18:08:26.012Z*

Hi [@Manuel](/u/manuel) ,

The **ADJUST\_AddContainerToPositions** function from **Labware\_Prooperty\_Query** will query the X,Y, and Z offsets prior to adding the container to the sequence positions and apply the offset in addition to what the labware definition is using. For example: If the base offset = 10 mm and you use a Z offset of -1 in the parameters, it will change the base offset to 9 mm.

If you want to query this value yourself, you can use the **FILE\_GetDefinitionFileValue** function and feed in the file path for the labware and use the input parameter of “Cntr.1.base” to get the base offset for the first index position. If your labware has the same container for all positions, then this is the value you will need to reference. Make sure to convert the return value from string to float after querying it.

[![image](images/6650_001_d0dbb40b284fe288d78d91ada4671784579e012e.png)

image1113×490 19.9 KB](images/6650_001_d0dbb40b284fe288d78d91ada4671784579e012e.png "image")

[![image](images/6650_002_ec82fcc844bfe2ea3db9f0ec6a3438192a27a693.png)

image1113×490 16.3 KB](images/6650_002_ec82fcc844bfe2ea3db9f0ec6a3438192a27a693.png "image")

---
