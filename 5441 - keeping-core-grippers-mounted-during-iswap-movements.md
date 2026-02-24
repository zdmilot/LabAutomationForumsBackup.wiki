# Keeping core grippers mounted during iSWAP movements

- **Topic URL:** https://labautomation.io/t/keeping-core-grippers-mounted-during-iswap-movements/5441
- **Topic ID:** 5441
- **Total Posts:** 5

---

## [Question #1] Ben (@ben)
*Posted: 2025-01-28T22:35:19.064Z*

does anyone know if this is possible without triggering a firmware error upon iswap movement? with the obvious caveat that we make sure there is no collision with the grippers for this particular movement

---

## [Reply #2] Eli Fine (@Eli.Fine)
*Posted: 2025-01-29T15:30:33.803Z*

I don’t know about CO-RE grippers specifically, but in the past (with heavy firmware work) I was able to keep tips mounted on all 8 channels while moving iSWAP, and also keep the iSWAP holding a lid while the tips were performing operations.

---

## [Reply #3] Ben (@ben)
*Posted: 2025-01-29T21:56:25.232Z*

do you know precisely the firmware commands i need to send? i wonder if there is a configuration bit on the robot that needs changing as well

---

## [Reply #4] Eli Fine (@Eli.Fine)
*Posted: 2025-01-29T22:23:02.542Z*

This was 2018, so my memory is fuzzy. But I think the issue was that the iSWAP had to be returned via firmware to precisely its “home” position before attempting any further commands. And its “home” wasn’t just the normal position the Venus command would send it to, it as more specific.

Aaron Danberry at Hamilton was involved in the project and he’s still there. If you reach out and say it was with Eli, he’ll remember (for better or worse ![:sweat_smile:](https://labautomation.io/images/emoji/twitter/sweat_smile.png?v=12 ":sweat_smile:"))

---

## [Reply #5] Huajiang Wei (@Huajiang)
*Posted: 2025-01-30T14:28:12.621Z*

several years ago, we also had this requirment, and we did some test with iSWAP and channel, but we failed. when iSWAP is moving, there can not be anything on the channels including tips/gripper. If you want to do it, you have to do some modification on firmware, which can be done only by Hamilton.

this is possible only if the iSWAP and channels are on two seperate arms.

---
