# [Resolved] Unable to access System Configuration Editor on Venus 4

- **Topic URL:** https://labautomation.io/t/resolved-unable-to-access-system-configuration-editor-on-venus-4/4729
- **Topic ID:** 4729
- **Total Posts:** 6

---

## [Question #1] Dev Trivedi (@Dev_T)
*Posted: 2024-10-17T21:20:07.576Z*

Hi,

I am unable to open the System Configuration Editor on Venus 4 (4.5.0.7977).

The usual Hamilton Vector error shows up:

![error system configuration editor](images/4729_001_aa75489c2c75d129a216d4df5f02fbfa2426daf2.jpeg)

Normally, after I click “OK” I can access the System Configuration Editor.

This time I cannot open the System Config Editor:

![error system configuration editor 2](images/4729_002_0917b07caa79db61b26e8cd35e63c9138c9dd246.jpeg)

Is there a fix for this? Do I need to reinstall Venus 4?

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-10-17T21:30:55.316Z*

See [this link](https://download.hamiltonsupport.com/wl/?id=bT2jOh2pnL71jiN3U7dxVcyfIIm2hPek) for a quick guide that describes the issue and resolution and below for another thread:

![](images/4729_001_48.png)
[Users.cfg not signed error repeatedly coming back](https://labautomation.io/t/users-cfg-not-signed-error-repeatedly-coming-back/3026) [Hamilton (Venus)](/c/hamilton-venus/7)

> Hey all,
> We frequently (once every other week to once a month) have the error " ‘users.cfg’ is not signed for this system!" come up on both our Hamilton Stars. We’re able to fix the error by repairing the software, but that erases all our user logins and we have to setup everyone’s logins each time it happens. Is there a way to prevent this from happening, or fix it without losing all our user logins? The only thing we have noticed is that it seems to happen around updates for Windows.
> Thanks, …

---

## [Reply #3] Dev Trivedi (@Dev_T)
*Posted: 2024-10-17T21:48:10.579Z*

Hi Eric, thank you for the link for the quick guide, I appreciate it.

However, the window for System Configuration Editor doesn’t show up when I click on it. The window is completely blank when I hover over it in the task bar. I can open System configuration on other computers running Venus 4.

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-10-17T21:51:33.864Z*

I understand, but the first error you get pertains to users.cfg so I would try and follow the guide and see if that also addresses the system config issue.

Please try closing out of the Hamilton application and deleting the Users.cfg from the following directory -

\HAMILTON\Config\Users.cfg

If you’re still seeing issues with the System Config Editor, then something else is going on…

---

## [Reply #5] Dev Trivedi (@Dev_T)
*Posted: 2024-10-17T22:01:01.193Z*

I tried the steps on the guide. I don’t see the User.cfg error. However, I still can’t see the System Configuration Editor window. I will try to reinstall Venus 4. Thank you for your response, Eric.

---

## [Reply #6] Dev Trivedi (@Dev_T)
*Posted: 2024-10-18T16:56:11.579Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) One of the Hamilton Apps Specialist recommended to click on view options within Task Manager.

![System Config - Task manager](images/4729_001_b8f26aca62f34cd9c16967623e761cb6497512c0.jpeg)

Clicking on “Maximize” will bring the window forward. Clicking any other option will not do anything.

Thank you both for your help and prompt responses!

---
