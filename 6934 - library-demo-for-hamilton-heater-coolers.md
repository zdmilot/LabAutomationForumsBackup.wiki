# Library Demo for Hamilton Heater Coolers

- **Topic URL:** https://labautomation.io/t/library-demo-for-hamilton-heater-coolers/6934
- **Topic ID:** 6934
- **Total Posts:** 13

---

## [Question #1] Nat (@Nat)
*Posted: 2025-11-24T17:58:43.931Z*

Hi,

Like the name states, I was wondering if there’s a library demo method for controlling the HHC modules? I installed the driver, physically plugged in my devices, verified that they are showing up on the device manager as COM ports, yet I can’t get it to work on Venus. First, I want to rule out that I am misusing the library somehow.

Thanks, Nat

---

## [Reply #2] Nat (@Nat)
*Posted: 2025-12-12T21:12:50.678Z*

Sorry for the ping [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton), but could I get any help on this? Or any additional manual on setting them up, in case I have missed something?

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-12-12T21:21:41.673Z*

Hi Nat,

Here is a [link](https://download.hamiltonsupport.com/wl/?id=Q3HwjD18xhudtEzrZy10jCILbR0t6pVV) to a folder containing the method and a test method. I hope this helps! If you need more info, then please provide more detail on your setup - what platform, if you’re plugging it into a system or using a control box, etc.

Thanks,

Eric

---

## [Reply #4] Nat (@Nat)
*Posted: 2025-12-12T21:39:05.039Z*

Hi [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton),

Thank you very much for the folder, as I will test them out shortly. In the meantime, we ran into another concerning issue as I was trying to troubleshoot the driver on my own. The computer of our robot got extremely hot, as one could cook an egg on it.

Looking in the task manager, there were several instances of the Hamilton com logger .exe that were opened and using a lot of CPU, which explains why our computer got hot. I do not know how long it stayed like this, but I guess that the com logger is related to the heater coolers, and the several instances popping up could be due to improper usage of the driver. But I want to confirm that with you.

Edit: As for my platform, I am running on VoV and connecting to 3 HHC via USB to the computer and their power source is connected to the Vantage

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-12-12T21:44:57.390Z*

What version of the HHC driver are you using? I recommend contacting your local support team to help diagnose and correct.

---

## [Reply #6] Nat (@Nat)
*Posted: 2025-12-12T21:48:50.364Z*

I am using the driver that is provided in the forum (Hamilton Heater Cooler (HHC) - HSL v2.0 (6603596-01 rev.B)), unless there’s a version specific for VoV?

---

## [Reply #7] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-12-12T21:53:06.792Z*

That should be the latest driver. I recommend submitting a service ticket with your local support so they can investigate and address.

---

## [Reply #8] Nat (@Nat)
*Posted: 2025-12-21T16:45:13.595Z*

Wanted to give a quick update and say that the demo worked and I can control my HHC now ![:slightly_smiling_face:](https://labautomation.io/images/emoji/twitter/slightly_smiling_face.png?v=14 ":slightly_smiling_face:") Thank you, Eric!

It confirmed that I wasn’t using the library properly since the daisy chain and output array parameters were tripping me up ![:sweat_smile:](https://labautomation.io/images/emoji/twitter/sweat_smile.png?v=14 ":sweat_smile:")

---

## [Reply #10] MSMDG (@MSMDG)
*Posted: 2026-01-20T09:26:43.672Z*

Hi Eric,

Do you have any demo/examples on how to connect/operate HHC modules when connected via a control box (the control box also has HHS connected to it) on a STAR?

---

## [Reply #11] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2026-01-21T14:30:39.938Z*

I will see what have, but can you confirm how many HHC and HHS devices? If the number of HHS devices is only 1 or 2, then I would recommend plugging those into the STAR TCC ports (if unoccupied) and using the control box just for the HHCs. Keeps things simpler and more straightforward.

---

## [Reply #12] MSMDG (@MSMDG)
*Posted: 2026-01-21T14:47:46.827Z*

Hi Eric, thank you for your prompt reply. We currently have 4 HHS and 2 HHC.

---

## [Reply #13] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2026-01-22T15:12:06.401Z*

I followed up and understand that currently, there is an issue with more than 4 HHS + HHCs on a control box. A firmware fix is being worked on, but I don’t have a status or know if it will be field upgradeable.

My recommendation would be to plug in the 2 x HHCs to the TCC ports with the appropriate cable for your platform. On the programming side, this makes it easier to split the devices so you can treat them with their own respective libraries.

---

## [Reply #14] MSMDG (@MSMDG)
*Posted: 2026-01-23T06:33:06.838Z*

Thank you Eric at the end we’ve connected the HHCs on the control box just for power and to the computer via usb for controlling the devices. The library you’ve previously shared on this thread seems to be working with this kind of setup on our STAR.

---
