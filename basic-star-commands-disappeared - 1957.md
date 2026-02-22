# Basic STAR Commands Disappeared

- **Topic URL:** https://labautomation.io/t/basic-star-commands-disappeared/1957
- **Topic ID:** 1957
- **Total Posts:** 3

---

## [Question #1] Jackson (@HamiltonUser)
*Posted: 2023-08-04T19:07:33.578Z*

![MicrosoftTeams-image](images/1957_001_3af5584a0491781373f63b83c5aa874ec7a49497.png)

The image shows the “ML\_STAR” dropdown menu of the toolbox on one of the two Hamilton robots (STAR and STARlet) we own. I’m not sure what happened, but many of the steps on our STARlet have disappeared, specifically those listed under “Single steps” and I can’t seem to get them back. On our STAR, this dropdown menu has a whole host of additional steps including initialization, CO-RE Grip commands, and a whole section of miscellaneous commands. I have been unable to find the library these are contained in and any help pointing me in the right direction would be greatly appreciated!

---

## [Reply #2] Evan (@evwolfson)
*Posted: 2023-08-04T19:59:01.357Z*

Check if your steps are enabled first

1. Tools>System Config

![image](images/1957_001_856c56f33472837f5e5456f529f91d1b79ce11c0.png)

2. Microlab STAR Tab > Step Selection

[![image](images/1957_002_e1c1be33a80b4703f9b881a83b1b423856251760_2_690x486.png)

image925×652 137 KB](images/1957_002_e1c1be33a80b4703f9b881a83b1b423856251760_2_690x486.png "image")

---

## [Reply #4] Jackson (@HamiltonUser)
*Posted: 2023-08-04T20:26:35.834Z*

Amazing! I’m not sure why I didn’t think to try this. I checked to make sure that “Low-level Steps” were set to visible in the “Instrument and Smart Steps” menu but it never crossed my mind to check the system config editor. Not sure how most of them were changed to hidden, but they’re back now! Thanks so much.

---
