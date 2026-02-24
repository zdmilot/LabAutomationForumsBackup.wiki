# Venus 6 - Invalid class string error from HSLRandom library

- **Topic URL:** https://labautomation.io/t/venus-6-invalid-class-string-error-from-hslrandom-library/7301
- **Topic ID:** 7301
- **Total Posts:** 4

---

## [Question #1] Hasitha Premathilake (@hpremathilake)
*Posted: 2026-02-13T20:15:37.481Z*

I am running a randomized distribution method that makes use of HSLRandom library, and it gives out this error during task scheduling “C:\Program Files (x86)\Hamilton\Library\HSLRandom\HSLRandom.hsl(349) : Invalid class string (0x23 - 0x2 - 0x39)”  
The method was Initially developed on Venus 5, but we have recently upgraded to Venus 6. All other methods works fine after Venus 6 upgrade. Greatly appreciate any help in fixing this.

---

## [Reply #2] Patrick (@PatrickM)
*Posted: 2026-02-13T20:53:43.967Z*

That’s a standard error when a library that is supposed to be installed has not been. I would recommend rerunning the installer.

---

## [Reply #3] Hasitha Premathilake (@hpremathilake)
*Posted: 2026-02-13T21:00:04.275Z*

Thank you, Patrick! Does this mean that even though I see the HSLRandom library files in the Hamilton\Library folder, and there is no indication that the library is missing when I open the method in Method Editor, there can still be issues with library installation?  

[![image](images/7301_001_a0dc92e3c0dd40c2644ec82619046ae018b77448.png)

image801×330 15.1 KB](images/7301_001_a0dc92e3c0dd40c2644ec82619046ae018b77448.png "image")

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2026-02-13T22:25:21.485Z*

Hi [@hpremathilake](/u/hpremathilake) ,

Like [@PatrickM](/u/patrickm) mentioned, this error is a result of an installer being required. The library files are present, but there is a dll that needs to be registered for the library to work. Once the installer is run, the error should go away.

---
