# Change colour of steps from specific libraries

- **Topic URL:** https://labautomation.io/t/change-colour-of-steps-from-specific-libraries/1857
- **Topic ID:** 1857
- **Total Posts:** 3

---

## [Question #1] tarun.chapman (@tarun.chapman)
*Posted: 2023-07-18T16:18:13.210Z*

Hi,

I was just wondering if there was a way to make steps of specific libraries show up as different colours? I know that we can customise to change the colour of error steps/comments/disabled steps, but I’d like to have that freedom with other libraries too, including self-made ones. Is that possible, either in venus or in the code of the library in HSL?

Thanks  
Tarun

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-07-18T16:46:17.688Z*

Hi [@tarun.chapman](/u/tarun.chapman),

While it isn’t possible to adjust the line colors for libraries, it is possible to change the image that appears on the left side of the command:

![image](images/1857_001_81ea040d018ac50a62d1f4dee6cb0b42811e1e28.png)

This example is a sub-method library made in Method Editor called “MettlerToledoWXSController.smt”. To get the icon to appear next to the commands, I made a bitmap of the image I wanted and named it to match the sub-method library name (MettlerToledoWXSController.bmp), as seen below.

![image](images/1857_002_d761132ba4c618055109b2daaa170422e78a3c90.png)

If the sub-method library in question is open in Method Editor, then close and re-open to make the icons appear.

Thank you,  
Dan

---

## [Reply #3] tarun.chapman (@tarun.chapman)
*Posted: 2023-07-19T08:09:02.143Z*

Hi Dan,

Thanks for the response. I’ll do that instead, thanks ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

Best wishes  
Tarun

---
