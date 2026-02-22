# Error: USB device is already configured

- **Topic URL:** https://labautomation.io/t/error-usb-device-is-already-configured/1808
- **Topic ID:** 1808
- **Total Posts:** 3

---

## [Question #1] Nat (@Nat)
*Posted: 2023-07-07T18:38:40.758Z*

Hi,

For context, I was running a protocol that worked perfectly fine. After the protocol was done, I tried to run it again (for another sample) but this error popped up instead. Anyone has any idea of how to resolve this error? Any help is much appreciated.

Thanks,  
Nat

[![Screen Shot 2023-07-07 at 2.33.31 PM](images/1808_001_ed63419fa6144e0b3ceb474a5ffa368f8ea588b8_2_690x415.jpeg)

Screen Shot 2023-07-07 at 2.33.31 PM1920×1157 43 KB](images/1808_001_ed63419fa6144e0b3ceb474a5ffa368f8ea588b8_2_690x415.jpeg "Screen Shot 2023-07-07 at 2.33.31 PM")

---

## [Reply #2] Nat (@Nat)
*Posted: 2023-07-07T18:54:52.057Z*

Issue has been resolved by another colleague. What I had to do was restart the monitor, then turn off the instrument. Once the desktop loaded, the machine was turned back on. Leaving this forum here in case someone runs into this issue.

---

## [Reply #3] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-07-07T19:01:00.045Z*

Hi [@Nat](/u/nat),

I’m glad to hear you got the issue resolved. Here is some additional information for the future:

1. This error occurs when the Run Control is already connected to the instrument, then Run Control is opened again and tries to reconnect. As the USB is already being used, it can’t connect twice so this error window pops up.
2. In some instances the Run Control window will close, but the application remains open and connected to the instrument in the background. Power-cycling the instrument like you did will sometimes resolve this, but another option is to use the Task Manager to manually close the hidden instance of Run Control. The Run Control will usually be seen under the Processes tab as its own App, but sometimes can be found under the Method Editor App if Run Control was opened from the Method Editor.

![image](images/1808_001_652165ee1987d635b33a874e015c6289807dd0a2.png)

Thank you,  
Dan

---
