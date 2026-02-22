# Hamilton Star Operating Humidity

- **Topic URL:** https://labautomation.io/t/hamilton-star-operating-humidity/3290
- **Topic ID:** 3290
- **Total Posts:** 5

---

## [Question #1] helizabeth (@helizabeth)
*Posted: 2024-03-27T15:49:39.542Z*

Hello,

I have a quick question about Hamilton Star Operating Humidity.

On this website, Hamilton states that the operating humidity is 30%-85% without condensation (  
[Microlab STAR Site Requirements](https://robotics.hamiltoncompany.com/microlab-star-site-requirements))

On the main Hamilton website, the operating humidity is listed as 15%-85% without condensation (<https://www.hamiltoncompany.com/automated-liquid-handling/compare-platforms>)

Which range is accurate?

Thank you!

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-03-27T16:21:31.596Z*

The operator’s manual states 15 to 85% (non-condensing) so I would go with that. I will let Marketing know about the discrepancy on the website.  
![image](images/3290_001_d54a5d292ca246394dc1022c5952987df26d7211.png)

Please note that the STAR is for indoor use only. I know a lot of customers would like to take their STAR outdoors to get some fresh air from time to time, but this is not recommended.

---

## [Reply #3] John (@Kastronaut)
*Posted: 2024-03-27T20:38:47.828Z*

This brings up an interesting point, if you are using a STAR in a higher altitude area are there any mitigations you recommend to customers? Colorado Springs is close to that altitude in sea level, for example.

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-03-27T23:05:17.800Z*

From a liquid handling perspective, you would see the following general behavior:

- As elevation increases, average dispense volume decreases (Altitude high → air density lower → spring force lower → dosage lower)
- As temperature increases, average dispense volume decreases (Temperature high → air density lower → spring force lower → dosage lower)
- As humidity increases, average dispense volumes increases (Humidity high → air density higher → spring force higher → dosage higher)

So these factors would affect the trueness of the pipetting and you would likely have to adjust the correction curve accordingly in the liquid class. I would not expect the precision to be affected.

---

## [Reply #5] hoai nguyen (@chips-a-hoai)
*Posted: 2024-03-28T15:42:39.937Z*

Don’t forget about our favorite friend static electricity. Low humidity causes low volume dispense to be less accurate.

---
