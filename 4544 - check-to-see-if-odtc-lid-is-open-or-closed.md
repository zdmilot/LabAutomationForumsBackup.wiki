# Check to see if ODTC Lid is Open or Closed

- **Topic URL:** https://labautomation.io/t/check-to-see-if-odtc-lid-is-open-or-closed/4544
- **Topic ID:** 4544
- **Total Posts:** 2

---

## [Question #1] partyparrot (@partyparrot)
*Posted: 2024-09-13T19:13:03.205Z*

Is there a way to programmatically check in VoV if the ODTC Lid is open or closed? Is there a status or something we can check in order to get this information? There have been a couple of times where we have accidentally crashed the TG into a closed ODTC and would like to prevent this from happening in the future by building a check that gets the lid status of the ODTC before any TG movements.

Thanks!

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-09-13T19:33:27.909Z*

Hi [@partyparrot](/u/partyparrot) ,

There is no function in the driver unfortunately. However, calling a **OpenDoor** command before a transport is always a good idea. If the door is already open, the method will move on to the next step. This will always ensure that the door is open for your transports to happen.

---
