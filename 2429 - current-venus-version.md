# Current Venus Version

- **Topic URL:** https://labautomation.io/t/current-venus-version/2429
- **Topic ID:** 2429
- **Total Posts:** 7

---

## [Question #1] hoai nguyen (@chips-a-hoai)
*Posted: 2023-11-13T19:07:46.456Z*

Just curious, what Venus version are people using?  
[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) Are most client still on Venus 4 for Hamilton STARs?

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-11-13T19:56:00.299Z*

There are many systems still on VENUS 4, but all new systems are shipping with VENUS 6. VENUS 6 is Windows 11 compatible so I presume that many of our accounts will upgrade when they also consider upgrading their OS.

---

## [Reply #3] John (@Kastronaut)
*Posted: 2023-11-14T14:08:47.643Z*

Is there anything specific we should know when we upgrade from Venus 4 to 6? We are trialing it on one of our systems soon.

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-11-14T14:23:12.751Z*

You will need new firmware when moving from VENUS 4 to 6, but I presume you are already arranging that with your local support team. See below for other considerations

**Methods:**

- Methods written in VENUS 1,2,3,4,5 or VoV can be run in VENUS 6
- Note - some custom libraries may not be compatible - ASW 3.1 (obsolete), ASW Custom Vector dialogs (newer version 1.1.4 available) and Step Tracker (newer version 1.62 available)
- VENUS 6 methods (requires 6.0.2) can be opened in earlier versions, but it will error if it uses new steps like new complex IF/ELSE, complex assignment with calculations, stop timer, Sequence-Get Remaining Positions)
- VENUS 6 liquid classes will fail to open in previous VENUS versions. VENUS 6 liquid class dataset now incorporates a new field to allocate MagPip parameters

**Operative System and SQL server:**

- Compatible with Windows 10 or 11
- Compatible with SQL server express 2019

---

## [Reply #5] Roooo (@Roooo)
*Posted: 2024-01-23T06:38:58.548Z*

Hi Eric, when you say ASW Custom Vector dialogs (newer version 1.1.4 available), does that mean that 1.1.4 is compatible and older versions are not or that none are compatible?

---

## [Reply #6] Julian (@Julian)
*Posted: 2024-01-23T09:07:47.215Z*

Hi, 1.1.4 is compatible with with Venus 6, older versions are not.

---

## [Reply #7] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-23T13:30:30.490Z*

This is correct!

---
