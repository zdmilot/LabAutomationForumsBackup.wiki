# DynamicDilutionModule Lib intended use

- **Topic URL:** https://labautomation.io/t/dynamicdilutionmodule-lib-intended-use/7155
- **Topic ID:** 7155
- **Total Posts:** 3

---

## [Question #1] Cem (@Cem96)
*Posted: 2026-01-21T13:19:46.743Z*

Hey Folks,

im planning to automate a method where some samples require a “simple” pre-dilution with fixed volumes before further processing.

I came across the DDMLib and from the help text it looks like it might be a good choice for some of the required logic.

Has anyone used this Library before for a similar task?  
[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) is there maybe a demo method available?

Im just wondering if my use case is what the library is intended to be used for.

Thanks in advance.

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2026-01-21T16:09:23.677Z*

I dug through my records and it looks like that library is from 2006 and was developed by our EU colleagues. I will follow up with them to see if there are any recent developments, but it is not one that is readily familiar or supported.

In the meantime, can you describe your use case? There may be other approaches that are more suitable.

Also, please let me know which help file you found reference to this DDMLib. Thanks!

Eric

---

## [Reply #3] Cem (@Cem96)
*Posted: 2026-01-21T16:55:54.572Z*

[![DDMLib Tool Box](images/7155_001_55f307b256708ea96a48e47d478e6c96bb795195_2_343x500.png)

DDMLib Tool Box614×893 65.1 KB](images/7155_001_55f307b256708ea96a48e47d478e6c96bb795195_2_343x500.png "DDMLib Tool Box")

  

[![DDMLib Help Menu](images/7155_002_9d0b8411c66e5c109b9f0462d8bf927682bfe680_2_690x482.png)

DDMLib Help Menu1443×1010 58 KB](images/7155_002_9d0b8411c66e5c109b9f0462d8bf927682bfe680_2_690x482.png "DDMLib Help Menu")

  
Hi Eric,

thanks for your reply, attached you can find some fast screenshots regarding the Library Toolbox/HelpMenu ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=14 ":slight_smile:")

My samples need to be matched to a worklist, then based on the value of the column “Pre-Dilution factor” e.g. 0,…,20 a 1:X dilution should be performed on a seperate carrier/plate.  
Then the positions of the created dilutions need to replace the original ones in the Load/Match Seqence before proceeding with standard addition, hydrolysis etc.

I thought the Library could be useful for data handling and allocation of dilution positions, though I dont really want to calculate dilution factors here.

Thanks,  
Cem

---
