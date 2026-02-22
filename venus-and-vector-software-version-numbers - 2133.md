# VENUS and Vector software version numbers

- **Topic URL:** https://labautomation.io/t/venus-and-vector-software-version-numbers/2133
- **Topic ID:** 2133
- **Total Posts:** 3

---

## [Question #1] max (@max)
*Posted: 2023-09-08T04:25:04.367Z*

Hi [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton), [@NickHealy\_Hamilton](/u/nickhealy_hamilton) and all the other hamilton guys up here,  
can you please explain clearly which version numbers of Vector and VENUS represent the same software?

Can you please also explain how to read the Vector and VENUS version number from an installed software?

In the trace file, as far as I know, only the Phoenix version number is given, so it would be great if you can also link this to the Vector and VENUS versions.

I think this is a question that all VENUS users are interested in and this thread could be a reference.

Thanks in advance!  
Max

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-09-08T13:53:02.090Z*

Hi Max,

For the VENUS software, you can determine the base software and device versions using the HxVersion.exe found in the C:\Program Files (x86)\Hamilton\Bin directory.

[![image](images/2133_001_61a551c8f8edb14d9a8169e480d082c8f5bacdf4_2_690x297.png)

image850×366 34.7 KB](images/2133_001_61a551c8f8edb14d9a8169e480d082c8f5bacdf4_2_690x297.png "image")

- The Phoenix version refers to the underlying base Vector software
- The ML\_STAR version refers to the device or instrument software version. Vector can support many different devices so depending on your setup, you may see other devices listed here. Note that you only get access to the ML\_STAR commands in VENUS if you link a method to a layout file with an ML\_STAR device.

In regards to the numbering, there’s a bit of history behind that. Originally, our software was just called Vector. When Vector 4.2 was released, it came with a lot of new features, so it was rebranded as VENUS one with VENUS standing for **VE**ctor **N**ew **US**er software. Unfortunately, this meant that the brand name was then off by one with the actual software version. For example, VENUS four is actually Vector 4.**5**.

This has all been changed in VENUS 6 so the brand name, the Phoenix version, and the instrument version are all aligned.

[![image](images/2133_002_6898dde87c42b6312808c19b2871162612d990c1.png)

image712×310 4.8 KB](images/2133_002_6898dde87c42b6312808c19b2871162612d990c1.png "image")

---

## [Reply #3] max (@max)
*Posted: 2023-09-09T17:42:16.043Z*

Thank you so much!

---
