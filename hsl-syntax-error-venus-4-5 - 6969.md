# HSL syntax error VENUS 4.5

- **Topic URL:** https://labautomation.io/t/hsl-syntax-error-venus-4-5/6969
- **Topic ID:** 6969
- **Total Posts:** 3

---

## [Question #1] Oleksandr (@Oleksandr)
*Posted: 2025-12-04T10:17:11.603Z*

Hello everyone,

I’m encountering an issue with the HSL syntax, and I’m not sure where it came from. Everything worked perfectly yesterday, and today this problem suddenly appeared. I’ve attached screenshots and the library files. If you need anything else, just let me know.

I’ve already checked these files on another PC — everything looks fine there. We haven’t changed anything; to be honest, we don’t even understand how or why. We have VENUS 4.5

[Lib.zip](https://mailenaminenet-my.sharepoint.com/:u:/g/personal/o_olishchuk_enamine_net/EaZdnH58k5VEjaHCrMR6c88BDswQXaEqWeQKX5EC3pMFXw?e=ZYkNwl)

[![Screenshot 2025-12-04 115941](images/6969_001_15cab50876be74a7692d6c190112263599324736.png)

Screenshot 2025-12-04 115941718×124 3.1 KB](images/6969_001_15cab50876be74a7692d6c190112263599324736.png "Screenshot 2025-12-04 115941")

  

[![Screenshot 2025-12-04 115906](images/6969_002_839dd612629efd3dddb5ea0eb4fc3249c7840e9b.png)

Screenshot 2025-12-04 115906773×126 2.69 KB](images/6969_002_839dd612629efd3dddb5ea0eb4fc3249c7840e9b.png "Screenshot 2025-12-04 115906")

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-12-04T13:37:21.935Z*

The fix in this post should apply to your issue. Please let us know if it helps resolve it!

![](images/6969_001_1720_2.png)
[How to fix undeclared Identifier](https://labautomation.io/t/how-to-fix-undeclared-identifier/2111/4) [Hamilton (Venus)](/c/hamilton-venus/7)

> That function was added in VENUS 4 so if you have recently imported methods written in VENUS 3 into your VENUS 4 and selected Overwrite all, it probably overwrote the HSLPTL libraries with an older version.
> [HSLPTL\_Pipette3.jpg]
> Here are the [default HSLPTL library files](https://download.hamiltonsupport.com/wl/?id=sILP5N0RzGyKIn1xnwtAuc6gtHNpZxWv) from VENUS 4. You can try overwriting those in your HAMILTON\Library folder.
> Also, as Starrif2263 mentions, double-check that you don´t have any HSLPTL library files imported in your HAMILTON\Methods folder. If in the method t…

---

## [Reply #3] Oleksandr (@Oleksandr)
*Posted: 2025-12-05T09:21:20.204Z*

Thank you! It works. ![:smiling_face_with_sunglasses:](https://labautomation.io/images/emoji/twitter/smiling_face_with_sunglasses.png?v=14 ":smiling_face_with_sunglasses:")

---
