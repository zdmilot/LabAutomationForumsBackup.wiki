# Bug report - ComputeContainerVolume

- **Topic URL:** https://labautomation.io/t/bug-report-computecontainervolume/3150
- **Topic ID:** 3150
- **Total Posts:** 4

---

## [Question #1] Bradley Bare (@BirdBare)
*Posted: 2024-03-08T20:52:55.400Z*

Can someone please tell me I am crazy?

[@AlvaroCuevas\_Hamilton](/u/alvarocuevas_hamilton) [@DanHartman\_Hamilton](/u/danhartman_hamilton) [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)

There has always been what appears to be a bug in the compute container volume function for containers with a V cone segment. I hoped it would be fixed in Venus 6 but it is not.

I made these slides years ago but I thought I would share hoping the function will be fixed.

[![image](images/3150_001_012c2973179154c4eb35b26bd05a3cec4f5e6a77.png)

image1264×672 26.4 KB](images/3150_001_012c2973179154c4eb35b26bd05a3cec4f5e6a77.png "image")

[![image](images/3150_002_5a73722d467ac8e66b989de6c9f47100d32a1f59_2_690x349.png)

image1571×795 168 KB](images/3150_002_5a73722d467ac8e66b989de6c9f47100d32a1f59_2_690x349.png "image")

[![image](images/3150_003_6439a110a11141ba63eb985763b881a647302045_2_690x300.png)

image1567×683 159 KB](images/3150_003_6439a110a11141ba63eb985763b881a647302045_2_690x300.png "image")

[![image](images/3150_004_630ae1bee4611e46efe1f23e7d7527e3e8691f21_2_690x347.png)

image1572×792 166 KB](images/3150_004_630ae1bee4611e46efe1f23e7d7527e3e8691f21_2_690x347.png "image")

[![image](images/3150_005_7e5cb7068b5ec01efca6558346c7083fd1000943_2_690x347.png)

image1442×726 136 KB](images/3150_005_7e5cb7068b5ec01efca6558346c7083fd1000943_2_690x347.png "image")

---

## [Reply #2] hoai nguyen (@chips-a-hoai)
*Posted: 2024-03-08T22:52:47.917Z*

Yup this error is persistent in Venus 6 and it’s causing a lot of LLD errors. Hopefully this gets resolved with the next update.

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-03-11T14:14:13.085Z*

This was brought up in [another thread](https://forums.pylabrobot.org/t/hslmlstar-measurecontainervolume2/273/3). For better volume estimates, avoid using a “v-cone base segment” in your container definition as the calculation for geometry is not correct and will underestimate the volume. Replace it with a “v-cone” with a smaller lower internal diameter.

There are currently no plans to change the v-cone base segment due to the need for backward compatibility so the recommendation is to create new labware definitions for better accuracy if needed.

---

## [Reply #4] Bradley Bare (@BirdBare)
*Posted: 2024-03-18T18:13:15.003Z*

It seems to me the bug is in the v-cone segment and not the v-cone base segment. Nonetheless good to know there are no plans to fix the bug.

---
