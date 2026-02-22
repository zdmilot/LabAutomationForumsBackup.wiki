# Labware 3D data

- **Topic URL:** https://labautomation.io/t/labware-3d-data/2520
- **Topic ID:** 2520
- **Total Posts:** 14

---

## [Question #1] Martin (@Martin)
*Posted: 2023-11-30T13:36:25.596Z*

Dear community,

I recognized that some of the labware 3D data models are stored as .x and others as .hxx files.  
I can access the 3D of .x files, but .hxx files seem to be special.

Do you know what the difference of these data files is and if there is a way to convert .hxx into .x files?

Thanks in advance and best regards  
Martin

---

## [Reply #2] Huajiang Wei (@Huajiang)
*Posted: 2023-11-30T14:14:27.843Z*

It is a special compressed file with .x files and texture image files

---

## [Reply #3] Brandon (@Brandon)
*Posted: 2023-12-01T17:23:58.851Z*

What is a good way to view and create .x files? that is something i’d like to look at soon in the future. Blender?

---

## [Reply #4] Lianbiao Cheng (@colobe)
*Posted: 2023-12-02T07:36:40.086Z*

Old version Blender

---

## [Reply #5] Martin (@Martin)
*Posted: 2023-12-10T08:57:39.244Z*

is there any solution how to transform .hxx to .x?

---

## [Reply #6] max (@max)
*Posted: 2023-12-30T08:25:58.166Z*

To the Hamilton guys: are you able to share your internal procedure to create these files?

---

## [Reply #7] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-01-03T16:43:33.366Z*

Direct X (.x) files can be exported by versions of Blender 2.79b and earlier, which is a free and prevalent software widely used for generating 3D models, renderings and animations. You will need to activate an internal plugin to enable export of .x files.

[Blender 2.79 download](https://www.blender.org/download/releases/2-79/)

Blender supports import of tons of different drawing file formats, so you can use pretty much any modelling software you want/have access to in order to generate the drawing if you don’t want to use Blender as the primary modelling software. Just be sure your model is properly scaled in mm.

Once generated, you can associate the .x file as a 3D model in any .rck, .ctr, .lid, or .tml labware definition. Dragging the definition on deck will allow you to view the drawing and see if it meets your desired standards. Sometimes I just copy an arbitrary labware definition and associate the .x file I am interested in and use the deck editor as a viewer. If you wanted to use an alternative method, a quick google search will likely yield tons of free online file converters.

Regarding generating drawings in modelling software, there are tons and tons of online resources (youtube) that provide exhaustive tutorials.

Hope this helps!

-Nick

---

## [Reply #8] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-01-03T16:47:13.272Z*

Note that the data within the .x file is used purely for cosmetic and rendering purposes. The data within the file has absolutely no impact on the labware definition parameters, and cannot be used as a substitute for defining the labware.

-Nick

---

## [Reply #9] max (@max)
*Posted: 2024-01-03T20:25:09.799Z*

Hi Nick  
Thank you so much. Could you also give some insights on the .hxx file format?  
Cheers  
Max

---

## [Reply #10] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-03T20:51:44.130Z*

We’re looking into this and will update the thread once we have more info!

---

## [Reply #11] Emile (@Emile)
*Posted: 2024-01-17T13:07:31.575Z*

![](images/2520_001_1720_2.png) EricSindelar\_Hamilton:

> e we have more info!

I’ve downloaded the “old” version of blender, but it doesn’t seem to have the ability to natively import .x files:  
![image](images/2520_002_f6efcac117a69a4c1f6cdbfe6c6bc5b08b8e7ff7.png)

Is there a perhaps plugin required?

---

## [Reply #12] Lianbiao Cheng (@colobe)
*Posted: 2024-01-17T14:25:04.624Z*

[![image](images/2520_001_caad5ecd2803d163b899c725e4fa33117d516543_2_690x412.jpeg)

image1920×1147 140 KB](images/2520_001_caad5ecd2803d163b899c725e4fa33117d516543_2_690x412.jpeg "image")

---

## [Reply #13] Emile (@Emile)
*Posted: 2024-01-17T14:46:51.768Z*

This allows exporting .x files, but still no import. I’ve made some custom labware for which I would much rather edit an existing file than start from scratch.

---

## [Reply #14] Zach (@Zach)
*Posted: 2024-09-06T05:09:25.917Z*

I have tried creating DirectX files from Blender 2.79a on Windows, but the model fails to render in the Hamilton Deck Editor. The rectangles representing the labware template positions are there, but the 3D model is not rendered at all.

Looking through the Blender settings and DirectX plugin settings, I have a few questions:

(1) Should I set the units to “Millimeters”? The model was originally made in a CAD program with the units defined in mm.

(2) What is the proper orientation of the model? When I imported the model into blender (it was exported from CAD as an FBX file), the model was oriented such that “up” was in the negative Y direction. Should the model “up” orientation actually be in the +Y direction?

[![Screenshot 2024-09-05 at 9.58.11 PM](images/2520_001_ef43e574a6bceaf2b63a48ea16353a66ab133b3e_2_690x432.jpeg)

Screenshot 2024-09-05 at 9.58.11 PM1920×1203 142 KB](images/2520_001_ef43e574a6bceaf2b63a48ea16353a66ab133b3e_2_690x432.jpeg "Screenshot 2024-09-05 at 9.58.11 PM")

(3) For the DirectX export options, which options need to be selected? Are the defaults OK? If I have the the “Up Axis” option as “Y”, then should my example model be rotated 180-deg in the Z-axis so that my model “up” orientation is in the +Y direction (see last image)?

[![Screenshot 2024-09-05 at 10.04.25 PM](images/2520_002_2c8069bf46dda307bb4a79c07bdb091f479d765a_2_291x500.png)

Screenshot 2024-09-05 at 10.04.25 PM598×1024 22.4 KB](images/2520_002_2c8069bf46dda307bb4a79c07bdb091f479d765a_2_291x500.png "Screenshot 2024-09-05 at 10.04.25 PM")

[![Screenshot 2024-09-05 at 10.07.37 PM](images/2520_003_7f0507a921621f29439dd5fc3fe2c6c78a412169_2_690x435.jpeg)

Screenshot 2024-09-05 at 10.07.37 PM1920×1212 142 KB](images/2520_003_7f0507a921621f29439dd5fc3fe2c6c78a412169_2_690x435.jpeg "Screenshot 2024-09-05 at 10.07.37 PM")

---
