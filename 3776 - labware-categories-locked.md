# Labware categories locked?

- **Topic URL:** https://labautomation.io/t/labware-categories-locked/3776
- **Topic ID:** 3776
- **Total Posts:** 3

---

## [Question #1] Nikolay (@Nikolay)
*Posted: 2024-06-05T15:33:41.047Z*

Hi all,  
I’ve been archiving unused labware files and leaving only those that are relevant to our system. At some point (don’t know when) I’ve lost the ablity to (re)assign labware categories - these buttons just greyed out. Does anybody know how to fix this please?  

[![image](images/3776_001_4296f7bc516823ef9386ee12121673aff0cd272f.png)

image1208×918 48.2 KB](images/3776_001_4296f7bc516823ef9386ee12121673aff0cd272f.png "image")

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-06-05T18:20:53.133Z*

Hi [@Nikolay](/u/nikolay),

For the greyed out buttons, make sure to go to the “Edit” menu then “Assign Labware Categories…” and not the “View menu”. Additionally, labware files that are default to VENUS or are set to Read Only do not allow any sort of editing, meaning only the “View” menu will be available.

As for the categories themselves being “Not Found”, this is likely due to files being moved, modified, or having changed security permissions. Depending on the version of VENUS installed, there are several .dat files in the “C:\Program Files (x86)\Hamilton\Labware” folder which control the category assignments. The two main files are “Category.dat” and “Index.dat”. I suggest checking that folder to confirm these files are still there and that their last modified date lines up with the last time new categories were added or the index generated.

Thank you,  
Dan

---

## [Reply #3] Nikolay (@Nikolay)
*Posted: 2024-06-06T09:58:53.132Z*

thank you very much [@DanHartman\_Hamilton](/u/danhartman_hamilton) ! indeed the problem was my selecting “Assigned labware categories” from the View menu, instead of the Edit menu - this is really embarassing ![:face_with_spiral_eyes:](https://labautomation.io/images/emoji/twitter/face_with_spiral_eyes.png?v=12 ":face_with_spiral_eyes:")

“Not Found” is due to removing a number of legacy categories which I wanted to reassing with the new ones but could not due to the above issue.

---
