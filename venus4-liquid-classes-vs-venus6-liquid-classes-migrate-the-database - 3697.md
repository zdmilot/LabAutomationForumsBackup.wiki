# Venus4 liquid classes Vs. Venus6 liquid classes "Migrate the database"

- **Topic URL:** https://labautomation.io/t/venus4-liquid-classes-vs-venus6-liquid-classes-migrate-the-database/3697
- **Topic ID:** 3697
- **Total Posts:** 2

---

## [Question #1] colin wehrhan (@cwehrhan)
*Posted: 2024-05-22T18:36:14.538Z*

Hi,

I was wondering if Venus4 and Venus6 .mdb liquid class data bases are backwards compatible. We use the same .mdb file across all our Venus4 instruments then when opening with Venus6 I was presented with:  
![image](images/3697_001_186ab128cd836a2efdfdc71bc74d68068ceba4d8.png)

If I do convert, will this database no longer be compatible with Venus4? Ideally we have one liquid class database across all our instruments. If need be we could maintain a separate .mdb for Venus6. Though now if we want to develop and keep all instruments up to data we have to update both .mdbs…

FYI I hit no to the convert and could not edit liquid classes in Venus6:

![image](images/3697_002_822fb83b240d52077cf5dd45a6bcdf51ce59f5e7.png)

---

## [Reply #2] labrat (@labrat)
*Posted: 2024-05-23T15:47:12.457Z*

No, they are not cross-compatible—venus 6 has a new dispense mode/different set of parameters for MagPip. Here’s a link to a comment from Eric back in November:

![](images/3697_001_1720_2.png)[Current Venus Version](https://labautomation.io/t/current-venus-version/2429/4)

> VENUS 6 liquid classes will fail to open in previous VENUS versions. VENUS 6 liquid class dataset now incorporates a new field to allocate MagPip parameters

---
