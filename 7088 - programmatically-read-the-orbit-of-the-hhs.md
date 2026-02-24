# Programmatically read the orbit of the HHS

- **Topic URL:** https://labautomation.io/t/programmatically-read-the-orbit-of-the-hhs/7088
- **Topic ID:** 7088
- **Total Posts:** 3

---

## [Question #1] max (@max)
*Posted: 2026-01-09T06:57:43.302Z*

Hi all,  
as the orbit of the HHS can vary according to the Hamilton manual, is there a way to programmatically read the installed orbit of the HHS?  
Cheers  
Max

---

## [Reply #2] Sorro (@Sorro)
*Posted: 2026-01-09T08:06:38.192Z*

Hey Max,  
you can use the “SendFirmwareCommand” from the HHS library and query the orbit with the command “VO” and an empty string for the parameter.  
This will return a string (“…bo##”) where ## is your orbit in 1/10 mm.  
HTH  
Sorro

---

## [Reply #3] max (@max)
*Posted: 2026-01-09T08:35:50.642Z*

thank you so much for the quick and precise reply

---
