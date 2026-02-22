# Communication, Cannot switch loading light on / off

- **Topic URL:** https://labautomation.io/t/communication-cannot-switch-loading-light-on-off/5387
- **Topic ID:** 5387
- **Total Posts:** 2

---

## [Question #1] Hans-Otto (@yunghans)
*Posted: 2025-01-15T12:35:02.972Z*

Running into this error out of nowhere.

Does anyone knows how to fix this and what the reason of this Error is?

Already tried to restart PC & Robot as well as run Run Control as admin.

[![IMG_8705](images/5387_001_a5ed40b70f8ae57400228190b74b66768f7ae704_2_375x500.jpeg)

IMG\_87051512×2016 1.92 MB](images/5387_001_a5ed40b70f8ae57400228190b74b66768f7ae704_2_375x500.jpeg "IMG_8705")

---

## [Reply #2] Hans-Otto (@yunghans)
*Posted: 2025-01-15T13:51:50.228Z*

Found the solution: this cable is too Long and has been broken over time & use:

[![IMG_8708](images/5387_001_2a12f6ba8e69e6058f3e058ef9e9b7533feef130_2_375x500.jpeg)

IMG\_87083024×4032 1.32 MB](images/5387_001_2a12f6ba8e69e6058f3e058ef9e9b7533feef130_2_375x500.jpeg "IMG_8708")

In order to use the robot without the lights one can deactivate «Loading indicators» the following way:

- Open STARService.exe
- Settings
- Instrument Configuration
- Next
- Uncheck «Loading indicators»
- Press Next until Finish

Now you can use the robot without lights on the front until your service engineer replaces the cable.

---
