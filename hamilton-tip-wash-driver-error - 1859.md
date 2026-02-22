# Hamilton Tip Wash Driver Error

- **Topic URL:** https://labautomation.io/t/hamilton-tip-wash-driver-error/1859
- **Topic ID:** 1859
- **Total Posts:** 3

---

## [Question #1] Bailey Randolph (@randob)
*Posted: 2023-07-19T12:56:02.165Z*

[![Hamilton_TipWashDriver_Error](images/1859_001_6e730168af93ce2436354782534ebcdcd229f5f6_2_690x312.jpeg)

Hamilton\_TipWashDriver\_Error1906×864 309 KB](images/1859_001_6e730168af93ce2436354782534ebcdcd229f5f6_2_690x312.jpeg "Hamilton_TipWashDriver_Error")

I am trying to install this Tip Wash Driver, but I am running into this error and it is stating that I already have a version of the driver installed. Not sure what it is looking for me to change here or delete from my control panel. I attached the log file from the driver error.

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-07-19T13:33:52.270Z*

Hi [@randob](/u/randob),

The error you’re receiving here isn’t due to having another version of the Tip Wash Driver, but instead another version of Microsoft Visual C++ installed on your computer. The driver is trying to install Visual 2017, but detects a (likely newer) version preventing the installer from continuing.

I’ve had similar issues in the past, which I resolved by uninstalling the newer version of Visual, installing the driver, then reinstalling the newer version of Visual that I previously uninstalled. Before doing this, I suggest setting a restore point on or performing a backup of the computer to have a recovery option in case the initial uninstall causes any issues.

Thank you,  
Dan

---

## [Reply #3] Bailey Randolph (@randob)
*Posted: 2023-07-19T13:45:22.920Z*

[@DanHartman\_Hamilton](/u/danhartman_hamilton) thank you for this insight I will look into that!

---
