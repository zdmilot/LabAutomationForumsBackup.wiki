# Visualize Hamilton carriers created with LabwareAssistant3D.exe

- **Topic URL:** https://labautomation.io/t/visualize-hamilton-carriers-created-with-labwareassistant3d-exe/1683
- **Topic ID:** 1683
- **Total Posts:** 8

---

## [Question #1] Bradley Bare (@BirdBare)
*Posted: 2023-06-13T13:34:27.692Z*

Howdy,

I’ve been creating custom carriers with the labware assistant tool. I would like to generate a jpeg or other image file for this custom carrier. As far as I know the labware tool only outputs .x and .tml files. Is there anyway to use these to get an image of the carrier?

I know this is possible because the deck layout editor shows an image when you load the labware. Just unsure which tool to use.

Thanks!

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-06-13T14:56:59.576Z*

Hello,

Generally speaking, for the 3D models, you’d need to create a model using a third-party software such as Blender, export to .x format and set it in the labware definition. Check out [this thread](https://forums.pylabrobot.org/t/creating-custom-3d-models/1481) for more info.

For the image, you can set this to a .png or .jpg. There are a lot of images found throughout the Hamilton\Labware directory or you can create your own. Keep the file size in mind - I don’t know what the limit is off-hand, but I would recommend keeping it around the size of the other images found in the directory (~100 to 200 KB).

When you use the Labware Assistant tool, it creates the .x model for the carrier for you, but it does not create an image.

[![image](images/1683_001_574debfd00377a4850d2269ac34fc6f642431819.png)

image593×624 6.25 KB](images/1683_001_574debfd00377a4850d2269ac34fc6f642431819.png "image")

Hope this helps!

-Eric

---

## [Reply #3] Bradley Bare (@BirdBare)
*Posted: 2023-06-13T15:03:17.372Z*

Thank you! Is it possible to generate an image using the 3d model file? I’m hoping I can just convert it somehow.

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-06-13T15:05:52.294Z*

I bet there is an option or if you have a simple screenshot application (Windows snipping tool, SnagIt, etc.), you can use that to get a jpg or png of the 3D model that is being displayed.

---

## [Reply #5] Bradley Bare (@BirdBare)
*Posted: 2023-06-13T15:08:19.273Z*

Fair. I’ll see if I can import in Blender and get a screenshot. Great suggestion!

---

## [Reply #6] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-06-13T15:14:23.150Z*

I’ll use this as an opportunity to promote [TechSmith’s SnagIt](https://www.techsmith.com/screen-capture.html). It’s become an essential tool in my repertoire and I invested in licenses for the Hamilton applications team. It’s extremely useful for custom dialogs, quick graphics for support issues, presentations, etc.

---

## [Reply #7] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-06-13T15:25:59.513Z*

You can also add the carrier to the deck layout, select it and press the SPACE bar to show only the graphic for that labware. If you hold down the shift key and press/hold left-click on the image using your mouse, you can rotate the image. Use the scroll bar to zoom in and out.

![image](images/1683_001_bf3798d4f4785cce0a8bf67cdc542f06991d13b9.png)

---

## [Reply #8] Bradley Bare (@BirdBare)
*Posted: 2023-06-13T15:50:06.632Z*

Oh my goodness that is exactly what I needed. You are the man!

---
