# Using several containers in the same rack

- **Topic URL:** https://labautomation.io/t/using-several-containers-in-the-same-rack/4543
- **Topic ID:** 4543
- **Total Posts:** 2

---

## [Question #1] StrainedHammy (@StrainedHammy)
*Posted: 2024-09-13T16:37:43.092Z*

Can this be done? I’d like to have a tube carrier that has a few different container types in it. The tubes will have to be loaded with an Autoloader and their barcodes scanned. Tubes may have low volumes so the different, correct container types will need to be in the single carrier.

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-09-13T19:06:32.743Z*

Hi [@StrainedHammy](/u/strainedhammy) ,

There are a couple of ways you can handle this.

**Within Labware Definition**  

[![image](images/4543_001_a8f13edd1f98da438c66f9bc7e79157ee006fd35_2_690x313.png)

image1568×712 77.4 KB](images/4543_001_a8f13edd1f98da438c66f9bc7e79157ee006fd35_2_690x313.png "image")

If you select Customized Container Layout within your rack definition, you can specify different containers and offsets per site. This would be under the assumption that the same types of containers are loaded in the same spots every time.

**Dynamically Swap Container**

*[Labware Property Query](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FLabware_Property_Query%20240823.pkg&mode=grid&download=1)* has a function that allows you to swap the container at run time. You need to have a sequence of the positions to swap, so you would need to have a way to determine which container needs to be loaded where.

[![image](images/4543_002_31e982f0dc755aa315097df5b0ac8496e4d5b750_2_690x188.png)

image1368×373 40.6 KB](images/4543_002_31e982f0dc755aa315097df5b0ac8496e4d5b750_2_690x188.png "image")

**Note:** The offsets are in addition to the rack definition offsets. So, for example, if Container A needs an offset of **12.5** and the rck definition is already offsetting by **10.0**, then that means you would use an offset of **2.5** within the method.

---
