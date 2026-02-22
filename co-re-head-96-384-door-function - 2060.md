# CO-RE HEAD_96_384; DOOR FUNCTION

- **Topic URL:** https://labautomation.io/t/co-re-head-96-384-door-function/2060
- **Topic ID:** 2060
- **Total Posts:** 8

---

## [Question #1] Oleksandr (@Oleksandr)
*Posted: 2023-08-25T14:26:19.145Z*

Hello everyone,

May I ask a few question about Microlab Star?

We have two robots, **first just 8-channel** and the **second 8-channel + 96 CO-RE HEAD** (I Hope you understand).

When we use **first one (robot)** our door is usually open and for some tasks it’s closed, but when we use the second robot, **ONLY 96 HEAD** we can`t work with open dood (only closed (always eror) ) Is it even possible to work with open door? Because as I said with 8-channel It does work.

And second quastion, we’re thinking to buy 384\_HEAD. Can we change 96 to 384 by ourself?

THANKS A LOT !!!

---

## [Reply #2] Evan (@evwolfson)
*Posted: 2023-08-28T12:52:57.301Z*

There’s a setting in the sys config that might help. However, I think there needs to be a change applied in the service software as well to full disable door locks.

[![image](images/2060_001_37694a88c40d87221d84ec1a6499f5db6d7fc7b7_2_345x134.png)

image915×357 76.2 KB](images/2060_001_37694a88c40d87221d84ec1a6499f5db6d7fc7b7_2_345x134.png "image")

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-08-28T13:03:55.164Z*

The cover monitoring is set in the service software and should be enabled for safety. This is typically confirmed during installs and PMs by the field service engineer. The system configuration editor in VENUS can then allow for the automatic locking of the cover during runtime.

Field upgrades for the 384 MPH are possible, but only by trained field service personnel.

If you need assistance getting in touch with your local sales and support team for either of these requests, please let me know.

---

## [Reply #4] Oleksandr (@Oleksandr)
*Posted: 2023-08-28T13:13:12.611Z*

We changed to “Disabled” and it still works only with 8-channel

---

## [Reply #5] Oleksandr (@Oleksandr)
*Posted: 2023-08-28T14:10:27.603Z*

I understand about safety, but sometimes we need opened door. From your words, we can’t change it?

---

## [Reply #6] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-08-28T14:23:09.905Z*

The door should be closed during runtime and only opened during user prompts when the system is not in motion. It is our current policy to not disable any safety mechanism on our platforms.

---

## [Reply #7] Oleksandr (@Oleksandr)
*Posted: 2023-08-28T14:32:08.773Z*

[![MicrosoftTeams-image](images/2060_001_01fbd4a134fefa16eb5202f47185218ddefc9b67_2_374x499.jpeg)

MicrosoftTeams-image1736×2320 458 KB](images/2060_001_01fbd4a134fefa16eb5202f47185218ddefc9b67_2_374x499.jpeg "MicrosoftTeams-image")

okay then, could you help with this erro?

---

## [Reply #8] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-08-28T14:46:49.083Z*

It looks like you have user authentication enabled on your system so the current user may not be added to the appropriate user group.

![image](images/2060_001_27182eb34624c0e09d3bba85310d0f987ece9745.png)

The user authentication system and its setup are covered in the programmer’s manual. If you still run into issues, then I recommend you get in touch with your local support to best resolve.

---
