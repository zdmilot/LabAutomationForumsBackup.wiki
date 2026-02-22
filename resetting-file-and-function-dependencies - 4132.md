# Resetting file and function dependencies?

- **Topic URL:** https://labautomation.io/t/resetting-file-and-function-dependencies/4132
- **Topic ID:** 4132
- **Total Posts:** 2

---

## [Question #1] NFred (@NFred)
*Posted: 2024-07-18T09:14:59.451Z*

Not sure if my tagline catches my meaning, but I am struggling with an issue when I would like to take a working protocol, let’s say a basic normalisation protocol, as a basis for building a new protocol.

Just by changing the input file it seems that the protocol gets broken, I think there are some dependencies between files and functions (or something else) that stay in place in the background? Because if it was not so, then it should not make a difference for the functionality of the script which actual file it is that I call “file1”?

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-07-18T14:49:37.569Z*

Hi [@NFred](/u/nfred),

In order to assist, we will require more specific information regarding what is broken in your method by changing the input file. Other than the ‘schema.ini’ file that gets generated for Structured Text Files, there aren’t any background dependencies between files and VENUS functions. All information pertaining to the file being input and how it is processed is method/run-specific.

Thank you,  
Dan

---
