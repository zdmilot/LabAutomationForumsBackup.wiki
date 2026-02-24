# Liquid seek height -update during method run

- **Topic URL:** https://labautomation.io/t/liquid-seek-height-update-during-method-run/6979
- **Topic ID:** 6979
- **Total Posts:** 4

---

## [Question #1] Kate (@TechsupportCLS)
*Posted: 2025-12-05T20:13:09.684Z*

Hi!  
Is it possible to adjust labware liquid seeking height in a method so that the seek height is variable across different instances of the same labware on the deck? I thought of trying to use the labware property query library, but I don’t know what string to input as i\_strPropertyKey.

[![image](images/6979_001_b5c10f74b195bb4e5d168d0299caa6bd663d3d5d_2_690x400.png)

image1352×785 101 KB](images/6979_001_b5c10f74b195bb4e5d168d0299caa6bd663d3d5d_2_690x400.png "image")

[![image](images/6979_002_70b5f43ccce6b827792ab9465a0129e972c7ed2f_2_690x430.png)

image1089×679 28.1 KB](images/6979_002_70b5f43ccce6b827792ab9465a0129e972c7ed2f_2_690x430.png "image")

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-12-05T21:04:00.790Z*

Hi [@TechsupportCLS](/u/techsupportcls) ,

That particular function only adjusts the labware properties for the labware on the deck layout:

[![image](images/6979_001_4a78e9cf154186836ae498d6d3b8c02bf15c2280.png)

image623×356 19.9 KB](images/6979_001_4a78e9cf154186836ae498d6d3b8c02bf15c2280.png "image")

You technically could adjust the labware definition value for seek height at run time, but you won’t see any change until the next run as the labware does not actively change. And even then, this change would apply to all instances to that labware which is probably not what you are looking for.

I think what you are looking for is to start the search lower as your volumes go down. If that is the case, then I believe this setting would handle that in the system config editor.

[![image](images/6979_002_6584767ff9c38c7ad219850144121f194ec22987.png)

image768×903 31.9 KB](images/6979_002_6584767ff9c38c7ad219850144121f194ec22987.png "image")

It requires sample tracking to be turned on, and I believe it alters the search start height after a volume has been set for a container. This may require you to detect the liquid level height, convert to volume and then set the container volume using **LabwareState:SetLabwareVolume**.

[![image](images/6979_003_b6dc83ca3faa033e8c71744ce08e552156364c2b.png)

image857×398 12.2 KB](images/6979_003_b6dc83ca3faa033e8c71744ce08e552156364c2b.png "image")

This would only need to be done once though. Sample tracking will start removing volume as you aspirate from the source.

---

## [Reply #3] Kate (@TechsupportCLS)
*Posted: 2025-12-05T21:41:13.688Z*

Thank you for replying so quickly!  
I’m actually trying to adjust the seek heigh for different buffers on the deck, some are around 30mm and others at 8mm. Would setting the expected volume functionally do the same thing?

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-12-08T14:52:22.391Z*

Hi [@TechsupportCLS](/u/techsupportcls) ,

I would expect this feature was made for this type of situation. Just be aware that if you set the volume height lower than what is actually in the reservoir, then you may start seeing unexpected cLLD errors as the search height would start below the reagent.

---
