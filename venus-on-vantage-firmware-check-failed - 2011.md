# Venus on Vantage: Firmware check failed

- **Topic URL:** https://labautomation.io/t/venus-on-vantage-firmware-check-failed/2011
- **Topic ID:** 2011
- **Total Posts:** 15

---

## [Question #1] Rick Wierenga (@rickwierenga)
*Posted: 2023-08-17T16:30:36.765Z*

Hi,

I’m trying to do a simple aspirate and dispense on a Hamilton Vantage. I’ve heard Venus on Vantage is the easiest way to do this, so that’s what I am using, but if people have been able to do this using Instinct / something else, I’d be happy to use that instead.

My current Venus method is just a super simple single variable assignment, so no actual hardware operations. It runs fine in simulation. Unfortunately, when trying to run this on the robot I get an error saying `Firmware check failed at modul C0-RE 96 Head, version on instrument S.1.00.06.01 2022-10-06 (XRP H0) (0x29 - 0x1 - 0x9)`.

What can I do to resolve / work around this error?

Thanks in advance!

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-08-17T17:01:45.269Z*

Hi Rick,

When VENUS Run Control is launched for a live (non simulated) run, there is a ‘run analysis’ phase executed prior to any method execution, in which Run Control connects to the VANTAGE and quickly runs a series of configuration checks. One of the checks is to scan which firmware rev is downloaded on each component.

You are running a recent version of MPH 96 version, which may not have existed upon release of the version of VoV you are running. I can help you out via DM.

-Nick

---

## [Reply #3] Rick Wierenga (@rickwierenga)
*Posted: 2023-08-17T17:05:03.649Z*

Thanks! I’ll DM you.

---

## [Reply #4] Ortiz (@silvioo)
*Posted: 2024-04-09T21:52:48.169Z*

Hello Nick, I am running into the same issue. Would you be open to sharing what the solution to this is?

---

## [Reply #5] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-04-10T13:58:38.474Z*

Hi [@silvioo](/u/silvioo)

There isn’t a cut and dry solution I can easily post to cover all scenarios.

This issue typically occurs in the following scenarios:

- A firmware upgrade is run without updating the accompanying version of VENUS/VoV for that firmware version, or without updating the firmware compatibility list (typically performed by Hamilton service at the time of firmware upgrade).
- VENUS/VoV reinstall occurs on a system that has had a firmware upgrade (updated firmware compatibility list is reset to default).
- Software downgrade occurs without firmware downgrade.

Do any of these situations apply? I would need to see traces of the failed run analysis to provide further consult, but generally this type of issue is best handled via your local Hamilton service support group.

If you need any assistance getting pointed in the right direction, let me know!

Thanks.

-Nick

---

## [Reply #6] Ortiz (@silvioo)
*Posted: 2024-04-10T19:13:14.420Z*

Hi [@NickHealy\_Hamilton](/u/nickhealy_hamilton) thank you! We acquired these instruments used so it is hard to say which of these is the root cause. The trace file does not really say much more than that. We have a second star in which we are getting the following error on a simple initialize step : `The instrument configuration descrived in the instrument configuration file does not match the configuration reported by the instrument. (Wrong setting oof instrument eject position; expected 0, received 13400.)`. Do you have any ideas about this one?

---

## [Reply #7] Rick Wierenga (@rickwierenga)
*Posted: 2024-04-10T19:27:24.764Z*

![](images/2011_001_48.png) silvioo:

> `The instrument configuration descrived in the instrument configuration file does not match the configuration reported by the instrument. (Wrong setting oof instrument eject position; expected 0, received 13400.)`. Do you have any ideas about this one?

go into the configuration manager and specify the trash at the correct location. this is separate from what you see in venus.

---

## [Reply #8] Ortiz (@silvioo)
*Posted: 2024-04-10T20:10:48.713Z*

[@rickwierenga](/u/rickwierenga) awesome, that worked. Finally got the instrument to initialize, unfortunately I’m getting another error towards the end of the initialize step. `H0:Main, Cannot reach the defined position. Check if the position reachable for each channel. On transport check if the labware is gfripped in the right direction or plate is fgripped with correct channels.]`

---

## [Reply #9] Drake (@drake.johnson)
*Posted: 2024-09-23T20:33:33.200Z*

Hey, I’m very new to using Hamilton for automation. Did you ever find a fix for this? I am encountering the same error as I try to set mine up.

---

## [Reply #10] Rick Wierenga (@rickwierenga)
*Posted: 2024-09-23T20:37:40.149Z*

[@NickHealy\_Hamilton](/u/nickhealy_hamilton) sent us an updated configuration file that worked

---

## [Reply #11] leahc (@leahc)
*Posted: 2024-11-05T21:49:58.292Z*

![](images/2011_001_48.png) NickHealy\_Hamilton:

> VENUS/VoV reinstall occurs on a system that has had a firmware upgrade (updated firmware compatibility list is reset to default).

Hi Nick,

We are running into a similar issue. We had to switch the computer that our Hamilton was running on, and re-install VENUS software. This was after upgrading to CORE II which I believe included a firmware update. Simulation works, but we get the following error when not in simulation:

> Microlab® STAR : Main - error; An error occurred while running Vector. The error description is: Firmware check failed at modul Main module, version on instrument 7.6S 25 2021\_11\_05 (GRU C0) (0x29 - 0x1 - 0x9)

---

## [Reply #12] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-11-05T22:05:18.796Z*

Hi [@leahc](/u/leahc)

Do you have access to the original PC, and does it still have its VENUS/VoV install intact? If not, was a backup of the Hamilton folder made?

If the answer to either question is yes, the easiest way to restore run control compatibility with your instrument would be to restore the VStar.cfg file from backup.

Locate from the original installation:

Hamilton\Config\VStar.cfg

and overwrite the existing file in your newer install.

If a backup isn’t accessible then it will need to be manually restored, which requires alternative recourse.

Thanks.

-Nick

---

## [Reply #13] leahc (@leahc)
*Posted: 2024-11-05T23:16:53.650Z*

Hi [@NickHealy\_Hamilton](/u/nickhealy_hamilton), that worked perfectly. Thank you!

---

## [Reply #14] Ann Kristin Lund  (@Annki)
*Posted: 2024-11-30T13:22:37.434Z*

Hi U,  
I got the same error with “Firmware check failed at Modul Main” when switch tha PC with Venus 3 version to PC with Venus 4 version. I needed to copy some folder from old PC to run a method i simulation mode. It did not work in Run Control I got the same error. Do you have any suggestion what to do?

---

## [Reply #15] Ann Kristin Lund  (@Annki)
*Posted: 2024-11-30T13:26:34.253Z*

Its a an old Hamilton STAR robot , rebuild to a NGS platform. I think that was in 2016/2017

---
