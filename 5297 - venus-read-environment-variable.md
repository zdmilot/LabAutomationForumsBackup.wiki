# Venus: Read Environment Variable

- **Topic URL:** https://labautomation.io/t/venus-read-environment-variable/5297
- **Topic ID:** 5297
- **Total Posts:** 3

---

## [Question #1] bryank (@bryank)
*Posted: 2024-12-22T20:06:07.101Z*

Using Venus 4.5. Is there a function to populate a variable with the value of a environment variable defined on host windows machine? Looked in HSLUtilLib and HSLUtilLib2 but didn’t find anything. You could run a shell command like set TEMP to see the temp file location but looks like shell just returns the exit code and not the output of the command. Thanks

---

## [Reply #2] Pascal Houtzager (@Pascal)
*Posted: 2024-12-23T11:29:13.045Z*

You can use the HSL Extension library

There is a library called “Windows” , I use it to obtain the system delimiter and timezone

[![image](images/5297_001_cf012eeb3f3b6f73e9fb359184d790177a0c1b98.png)

image827×208 16.3 KB](images/5297_001_cf012eeb3f3b6f73e9fb359184d790177a0c1b98.png "image")

Edit/  
In more specific, use the GetSpecialDirectory with option 3 (TEMP folder) IIRC

---

## [Reply #3] bryank (@bryank)
*Posted: 2024-12-23T16:40:59.537Z*

Thanks!

---
