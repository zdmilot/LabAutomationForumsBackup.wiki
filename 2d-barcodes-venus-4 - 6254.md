# 2D Barcodes & VENUS 4

- **Topic URL:** https://labautomation.io/t/2d-barcodes-venus-4/6254
- **Topic ID:** 6254
- **Total Posts:** 3

---

## [Question #1] WL (@Rakanishu)
*Posted: 2025-06-30T22:20:33.037Z*

My lab has a STARlet that has an autoloader with a camera, but we are running VENUS 4 software. The V4 programmer’s manual has no mention of 2D barcode scanning.

Does VENUS 4 have the ability to read in 2D barcodes? Is there a library add-on workaround?

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-06-30T22:36:21.966Z*

Hi [@Rakanishu](/u/rakanishu) ,

Does your autoload have a Cognex Side car (Autload with a second scanner attached to the side) or is the Autoload a 2D Autoload? If the latter, then Venus must be updated to at least VENUS 5 to be compatible with the 2D autoload. If the former, there is a library that’s associated with the Cognex side car functions.

---

## [Reply #3] WL (@Rakanishu)
*Posted: 2025-07-01T16:06:42.483Z*

We have a 2D Autoload, so we will need to update VENUS. Thank you [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) !

---
