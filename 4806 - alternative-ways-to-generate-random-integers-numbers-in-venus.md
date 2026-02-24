# Alternative ways to generate random (integers) numbers in Venus?

- **Topic URL:** https://labautomation.io/t/alternative-ways-to-generate-random-integers-numbers-in-venus/4806
- **Topic ID:** 4806
- **Total Posts:** 7

---

## [Question #1] L001 (@L001)
*Posted: 2024-10-31T15:18:53.904Z*

HSLRandom returns an unknown error…while i investigated the source code of the lib, the error occours on CheckObject and LibraryCOMObject functions/variables. Venus originally reports the error at line 349. Specifically, venus returns: invalid characters.

Venus v4.4.0  
HSLRandom 2.0.0

[![image](images/4806_001_8a9d78c4a4ae7b7f46b46a6814af7b4db23d8982.png)

image1086×251 3.44 KB](images/4806_001_8a9d78c4a4ae7b7f46b46a6814af7b4db23d8982.png "image")

![image](images/4806_002_6898a82f2b71b96eba63ffe80d90656fa5e67cdf.png)

---

## [Reply #2] Gareth Price (@Gareth)
*Posted: 2024-10-31T15:26:51.913Z*

There may be an installer that needs to be run with HSLRandom (I dont have it so can’t say for sure) - have you run that? If it’s to do with CheckObject, it may not be able to create the instance to the COM registered object

---

## [Reply #4] L001 (@L001)
*Posted: 2024-10-31T15:33:48.567Z*

Hi Gareth

Thank you for your time!

looking at the installer of Venus 4.4, i noticed there is a COM object library

[![image](images/4806_001_5ff791f66266aa884fe55d6f6137588e1a4acff2.png)

image692×520 50 KB](images/4806_001_5ff791f66266aa884fe55d6f6137588e1a4acff2.png "image")

which is installed

---

## [Reply #5] Gareth Price (@Gareth)
*Posted: 2024-10-31T15:34:51.782Z*

Ah sorry, I meant there may be an installer for HSLRandom specifically, not the COM object library for Venus itself…

---

## [Reply #6] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-10-31T15:35:28.283Z*

The HSL Random library requires its own installer to be run - see [this link](https://download.hamiltonsupport.com/wl/?id=ztJYm5WqiMaDl1OldEFhRaOnWJPvBobh) to download. I just tested it right now on a new setup with the functions you have in the image and it worked without issue.

---

## [Reply #7] L001 (@L001)
*Posted: 2024-10-31T15:35:36.914Z*

Oh, found it  
[HSLRandom Library Installer version 2.0.zip :: Hamilton](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FHSLRandom%20Library%20Installer%20version%202.0.zip&mode=grid)

tryin again

---

## [Reply #8] L001 (@L001)
*Posted: 2024-10-31T15:41:44.461Z*

Thank you Eric!

Unfortunately my company is blocking .zip downloads but now i know that we may have an issue with our local installation

---
