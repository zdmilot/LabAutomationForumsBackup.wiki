# Hamilton Venus Software Issue

- **Topic URL:** https://labautomation.io/t/hamilton-venus-software-issue/6962
- **Topic ID:** 6962
- **Total Posts:** 2

---

## [Question #1] David T (@trand16)
*Posted: 2025-12-03T10:25:47.880Z*

Hey all,

When I tried to set up a computer as a Hamilton instrument computer, I ran into issues. To be more specific, I am trying to replace a Hamilton computer (that is able to run scripts) with a company computer. The new company computer is causing the issues. Anybody have solution(s)? I found this other post <https://labautomation.io/t/venus-on-vantage-firmware-check-failed/2011> which suggested taking this `Hamilton\Config\VStar.cfg` from the original installation and replacing it on the new computer. However, I don’t see that file in my old computer which worked.

Thanks all!  
-David

**Maintenance and Verification - Error:**

```
An error occurred while running Vector.

The error description is:
Firmware check failed at modul Main module, version on instrument is 7.6S 25 2021_11_05 (GRU C0)
(0x29 - 0x1 - 0x9)
```

[![Star 1 Error](images/6962_001_753d7499314342c16820bddd56110003c92f2507.png)

Star 1 Error398×201 14.1 KB](images/6962_001_753d7499314342c16820bddd56110003c92f2507.png "Star 1 Error")

**STARService - Error:**

```
Run-time error '-2147221164 (80040154)':

Class not registered
```

[![Untitled](images/6962_002_6a3356be863c41479f21022acde8d16de67fec23.png)

Untitled313×160 12.7 KB](images/6962_002_6a3356be863c41479f21022acde8d16de67fec23.png "Untitled")

---

## [Reply #2] Matthew Smith (@MatthewSmith_Hamilton)
*Posted: 2025-12-03T19:29:38.936Z*

Hello [@trand16](/u/trand16),

The firmware for the master module (7.6S…) that is on your instrument is for STAR. So your config folder would not have VStar.cfg file because that file is for VANTAGE. Instead, you should be looking for a file called ML\_STAR.cfg in the same folder location.

You are more than welcome to transfer this file from the old computer to the new one and give it a try, but back up the one on the new computer first. The last section of that file is what lists firmware compatibilities. Might I ask what version of Venus you are installing? You can also go the route of putting newer firmware on your system as well.

Matt

---
