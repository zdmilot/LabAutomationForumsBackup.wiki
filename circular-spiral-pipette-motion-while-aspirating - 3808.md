# Circular/spiral pipette motion while aspirating

- **Topic URL:** https://labautomation.io/t/circular-spiral-pipette-motion-while-aspirating/3808
- **Topic ID:** 3808
- **Total Posts:** 2

---

## [Question #1] l (@Not-So-EasyBlood)
*Posted: 2024-06-11T15:18:38.841Z*

Hey friends, Im hoping to achieve a maneuver that I’ve seen the Tecan do for blood processing - pipetting in a circular motion with wide-bore tips to collect buffy fractions  
Im using the easyBlood framework and the default buffy transfer just takes sample from the middle of the tube and leaves most of the collectable buffy around the sides. Tecan blood processing uses a pretty slick circular motion that works insanely well and I’d like to replicate this on our hamilton ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:") Anybody have any best practice advice?

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-06-11T17:43:42.176Z*

Hi [@Not-So-EasyBlood](/u/not-so-easyblood) ,

Have you checked out Hamilton’s Liquid Fractionation Control that uses TADM to determine the phase transitions? There is a buffy removal command that uses multiple aspiration steps within the tube to get around the edges to increase buffy removal. You can see a video of it below:

[Buffy Removal - LFC.mp4](https://hamiltonmarketing-my.sharepoint.com/:v:/g/personal/brandon_bare_hamiltoncompany_com/EYOW0K4wwShPmpmR5IpNOEUBASZf2KxvXuddp6SUwVso-w?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=cuIquv)  
Password: **Hamilton2024**

We also recently had a [Webinar](https://www.hamiltoncompany.com/webinar/pressure-based-liquid-fractionation-technology) on this technology.

---
