# Installer for HamiltonDriverTools version 4.5

- **Topic URL:** https://labautomation.io/t/installer-for-hamiltondrivertools-version-4-5/6508
- **Topic ID:** 6508
- **Total Posts:** 5

---

## [Question #1] JGolde (@JGolde)
*Posted: 2025-08-28T00:25:50.857Z*

Anyone have the installer for HamiltonDriverTools version 4.5?

Thanks.

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-08-28T18:07:57.234Z*

Hi Justin,

I don’t have a copy of 4.5 handy, but I uploaded version 4.7 [here](https://download.hamiltonsupport.com/wl/?id=BcQDFSdr2lKaIbV7caaQlhXRUHhNGm3K).

Best regards,

Eric

---

## [Reply #3] JGolde (@JGolde)
*Posted: 2025-08-28T18:20:32.208Z*

Thank you Eric!

Do you know if 4.7 is for Venus 6v spefically. The instrument we are having issues on is Venus 4. Also, is there an updated Inheco installer that need be updated with the new driver tools version?

---

## [Reply #4] Matthew Smith (@MatthewSmith_Hamilton)
*Posted: 2025-08-29T13:56:05.016Z*

Hi Justin,

If you are referring to using the Inheco ODTC, the ODTC driver you would want to use will also install the respective version of DriverTools. For example, ODTC v1.9 will install DriverTools v4.7. And ODTC v1.1.1.3 will install DriverTools v3.2. So when you install the ODTC driver it might be better to first make sure you also don’t have DriverTools already installed on the target PC as well as make sure there are no “Hamilton DriverTools” folders in the library/methods folder. I added methods folder because sometimes method imports like to place another DriverTools folder there.

Matt

---

## [Reply #5] JGolde (@JGolde)
*Posted: 2025-08-29T16:26:16.803Z*

Thank you Matthew,

Any chance that we could get installer 1.9 as we have the old version 1.1.1.3 and would love to get our systems on te latest. So our hypothesis seems to be correct that we had an incompatability between the DriverTools 4.5 and the 1.1.1.3.

So is ODTC v9 the latest and greatest?

Justin

---
