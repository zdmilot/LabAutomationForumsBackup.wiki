# Method Manager 2 Errors

- **Topic URL:** https://labautomation.io/t/method-manager-2-errors/4932
- **Topic ID:** 4932
- **Total Posts:** 4

---

## [Question #1] zachary.milot (@zachary.milot)
*Posted: 2024-11-08T00:41:37.977Z*

When running methods on the New Method Manager 2 we sometimes get an error like the one shown in the image below:

![Untitled](images/4932_001_7f8b1187d1ba97a032eb6a554515d9812f41fe49.png)

One or more arguments are invalid (Parameter out of range or missing Parameter ‘’) (0x28 - 0x1 - 0x3)

We usually just run the program again and it works but this isn’t an ideal end user experience, any advice to resolve this without telling users to just try again until this error goes away?

---

## [Reply #2] labrat (@labrat)
*Posted: 2024-11-08T17:39:50.767Z*

Do you get the same error message if you run the program straight from run control? i.e. without the Method Manager shortcut

---

## [Reply #3] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-11-08T18:02:58.120Z*

Hi [@zachary.milot](/u/zachary.milot) ,

I think this issue presents itself when the button from the Method Manager is rapidly pressed. This results in the system attempting to connect to the instrument multiple times.

---

## [Reply #4] zachary.milot (@zachary.milot)
*Posted: 2024-11-08T22:15:24.944Z*

Nope just on method manager

---
