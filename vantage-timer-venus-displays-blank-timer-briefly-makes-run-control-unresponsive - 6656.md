# Vantage Timer (Venus) Displays Blank Timer Briefly, Makes Run Control Unresponsive

- **Topic URL:** https://labautomation.io/t/vantage-timer-venus-displays-blank-timer-briefly-makes-run-control-unresponsive/6656
- **Topic ID:** 6656
- **Total Posts:** 2

---

## [Question #1] John (@Kastronaut)
*Posted: 2025-10-01T17:19:52.288Z*

Hi Everyone,

I’m experiencing a timer issue on a Vantage where I am confident the logic should work, but the current timer display causes a “025-10-01 12:47:39> SYSTEM : Execute method - error; An error occurred while running Vector. The error description is: Unspecified error (0x23 - 0x0 - 0x0) , DisplayThread.cpp(58)” and makes run control unresponsive, and the method is not proceeding after my timer is complete.

Any ideas?

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-10-01T18:02:41.919Z*

Hi [@Kastronaut](/u/kastronaut),

This error occurs when the ‘Timer: Wait For’ command is called for a Timer that hasn’t been started yet using the ‘Timer: Start’ command. It is possible to call the ‘Timer: Read Elapsed Time’ command for a Timer that hasn’t been started, which will yield a return of zero. This can be used to help confirm whether this is the error you’re experiencing.

Thank you,  
Dan

---
