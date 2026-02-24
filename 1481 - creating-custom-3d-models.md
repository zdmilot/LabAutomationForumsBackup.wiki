# Creating custom 3D models

- **Topic URL:** https://labautomation.io/t/creating-custom-3d-models/1481
- **Topic ID:** 1481
- **Total Posts:** 2

---

## [Question #1] Zach (@Zach)
*Posted: 2023-05-06T21:25:47.594Z*

Hi there,

I am interested in creating 3D models for customized labware. The 3D model format required by Venus seems to be `.x` files, which as I understand it is a DirectX 2.0 file on Windows.

I can’t find any sources for creating DirectX files. I’ve looked at the MeshConvert tool by Microsoft for something that can convert a OBJ or STL into a `.x` file, but it looks like it is a legacy format being phased out in favour of the `sdkmesh`.

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) do you have any recommendations for creating 3D models that can be used in the labware configuration on Venus?

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-05-08T13:13:36.769Z*

[@Zach](/u/zach) - Legacy versions of Blender can be used to export drawings to direct x format.

If you do not know how to use Blender, it isn’t much of an obstacle. You can use whatever modelling software you want generate your drawing, export in a format that can be imported by Blender (numerous formats supported) and export as .x

<https://forums.pylabrobot.org/t/3d-models-view-and-hamilton-labware-editor/1064/2>

-Nick

---
