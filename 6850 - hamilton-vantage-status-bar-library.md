# Hamilton Vantage Status Bar Library?

- **Topic URL:** https://labautomation.io/t/hamilton-vantage-status-bar-library/6850
- **Topic ID:** 6850
- **Total Posts:** 3

---

## [Question #1] Jon (@jlam036)
*Posted: 2025-11-12T22:29:00.869Z*

Does anyone know how to control the Status Bar on the Vantage? During a run it is stuck at like 20% the whole time. I was wondering if there is a library or something I can implement to move the status bar when it reaches certain parts of my script.

Thanks!

---

## [Reply #2] Sorro (@Sorro)
*Posted: 2025-11-13T06:22:14.430Z*

It’s a standard command in the “Single Steps” section of your instrument.  

[![image](images/6850_001_0fc9f49458dc19fd9e15f098495286b58727605d_2_438x500.jpeg)

image554×631 112 KB](images/6850_001_0fc9f49458dc19fd9e15f098495286b58727605d_2_438x500.jpeg "image")

If you can’t find it there, check the “Step Selection” of your instrument in the System Configuration Editor, that this step is set to “Step visible”:

![image](images/6850_002_2a22ebe7f6794afe410fa61f5761437a18ac57eb.png)

HTH

---

## [Reply #3] Jon (@jlam036)
*Posted: 2025-11-13T17:31:37.600Z*

Thank you! It was hidden which is why I couldn’t find it.

---
