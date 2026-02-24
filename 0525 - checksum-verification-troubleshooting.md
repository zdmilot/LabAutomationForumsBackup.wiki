# Checksum Verification Troubleshooting

- **Topic URL:** https://labautomation.io/t/checksum-verification-troubleshooting/525
- **Topic ID:** 525
- **Total Posts:** 6

---

## [Question #1] Stefan Golas (@Stefan)
*Posted: 2022-10-06T19:02:54.374Z*

Hi,

It has traditionally been standard practice for PyHamilton users to disable checksum verification in order to use the Venus universal method that provides an API to the Hamilton robot. In general, checksum verification will block run control from running the universal method. I would like to know if there is a way to ship our package without requiring users to do this, in case they need to use checksum verification. [@melinda.rivera](/u/melinda.rivera) and others at GSK are also wondering this question.

I’d also like to understand the potential use-cases of checksum verification and whether it is advisable to avoid this entirely.

Thanks as always,  
Stefan

---

## [Reply #2] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2022-10-06T20:36:52.488Z*

Hello [@Stefan](/u/stefan),

From Hamilton’s standpoint, Checksum Verification is a necessary feature for regulatory compliance and to ease the submission process for individual labs or projects seeking IVD (or IVD-R) labeling, as well as just generally any laboratory adhering to 21 CFR Part 11 guidelines, specifically “Validation of systems to ensure accuracy, reliability, consistent intended performance, and the ability to discern invalid or altered records”:

[![2022-10-06_12-57-18](images/525_001_13770c56c58cbf7b713812cf1080a3b6f49275f6_2_690x463.png)

2022-10-06\_12-57-181187×798 97.9 KB](images/525_001_13770c56c58cbf7b713812cf1080a3b6f49275f6_2_690x463.png "2022-10-06_12-57-18")

What does PyHamilton do that invalidates the Checksum of Hamilton files? Which files are impacted?

~William

---

## [Reply #3] Stefan Golas (@Stefan)
*Posted: 2022-10-06T20:45:24.721Z*

I don’t know what causes the checksum invalidation (or what could cause it). It seems like a checksum validation would need two checksums, one for the method being tested and one as a reference point to test against. I understand in general how this could be used for regulatory compliance, but not how it is being used in Venus.

The universal method [here](https://github.com/dgretton/pyhamilton/blob/master/pyhamilton/star-oem/VENUS_Method/STAR_OEM_noFan.hsl) is the one that gives checksum errors.

---

## [Reply #4] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2022-10-06T20:52:14.276Z*

Was this file modified externally from Method Editor (e.g. Any other Text Editor such as Notepad++)? Method Editor generates the checksum when you save, so it should remain valid as long as it’s not edited with another program. Can you send the exact error message and when you are receiving this error?

---

## [Reply #5] Stefan Golas (@Stefan)
*Posted: 2022-10-06T21:03:22.416Z*

Ah that’s a really good suggestion, I’ll try to reproduce the error on my end with that in mind.

---

## [Reply #6] Yolan Weiler (@weiyolan)
*Posted: 2025-03-14T09:43:45.760Z*

I understand that the VerifyCheckSum function caluclates the checksum of a file and compares it to the initial checksum value. Where is the initial checksum value stored? I might have misunderstood how it actually works. Thanks !

---
