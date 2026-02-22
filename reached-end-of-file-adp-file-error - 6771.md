# Reached end-of-file (.adp file) error

- **Topic URL:** https://labautomation.io/t/reached-end-of-file-adp-file-error/6771
- **Topic ID:** 6771
- **Total Posts:** 3

---

## [Question #1] Nat (@Nat)
*Posted: 2025-10-24T16:32:53.726Z*

Hi everyone,

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) [@BrandonBare\_Hamilton](/u/brandonbare_hamilton)

Sorry for the ping, but I ran into this unexpected error that I do not know how to resolve. One of the methods I am trying to run encounters an error at the end of it (see below):

[![IMG_4825.HEIC](images/6771_001_f23fb20cef84880435e0481919674e0e6fc51459_2_333x250.jpeg)

IMG\_4825.HEIC4032×3024 4.99 MB](images/6771_001_f23fb20cef84880435e0481919674e0e6fc51459_2_333x250.jpeg "IMG_4825.HEIC")

Looking into that file, I noticed that it is blank, unlike the other files, causing the error, but I am confused as to how this could happen and how to fix this. I tried overwriting the method again to see if it would propagate automatically, but no.

[![Screenshot 2025-10-24 at 12.29.04 PM](images/6771_002_54c7849dee79d9f79857e042339e44365a6d488b_2_632x500.jpeg)

Screenshot 2025-10-24 at 12.29.04 PM1250×988 132 KB](images/6771_002_54c7849dee79d9f79857e042339e44365a6d488b_2_632x500.jpeg "Screenshot 2025-10-24 at 12.29.04 PM")

Mind you, this method has not been modified; it is used almost every day, and is the only method run on this instrument. Although other things did happen on the computer itself that I won’t get into much detail (not enough storage available on the computer, Method Manager was not working anymore, etc). But after resolving all of that, this error popped up when I was making sure everything would run smoothly.

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-10-24T16:48:45.799Z*

Hi [@Nat](/u/nat),

I can’t explain why this file is an experiencing an issue, however, to resolve it you can delete the .adp file and run the method. A new .adp file should automatically generate by the end of the run.

Thank you,  
Dan

---

## [Reply #3] Nat (@Nat)
*Posted: 2025-10-24T17:42:31.855Z*

Hi, [@DanHartman\_Hamilton](/u/danhartman_hamilton)

Thank you very much, as it did fix the error! ![:slightly_smiling_face:](https://labautomation.io/images/emoji/twitter/slightly_smiling_face.png?v=14 ":slightly_smiling_face:")

---
