# Editing Daily Maintenance Protocol

- **Topic URL:** https://labautomation.io/t/editing-daily-maintenance-protocol/4273
- **Topic ID:** 4273
- **Total Posts:** 16

---

## [Question #1] partyparrot (@partyparrot)
*Posted: 2024-08-08T13:35:18.922Z*

Hi,

I want to edit the Daily Maintenance HSL protocol so that we do not have to click through the prompts and just allow them to timeout after a few seconds. Is there anything I should be worried about or consider regarding editing this protocol?

Thanks!

---

## [Reply #2] cdm (@cdm)
*Posted: 2024-08-16T17:03:22.327Z*

[@partyparrot](/u/partyparrot) I remember asking the Hamilton programmer to do this for us, and was sternly informed this was a bad idea, we shouldn’t do it … Since I have to change gloves everytime I use computer mouse/keyboard, I really wish it was a walk away method. Currently, we have to stand there throughout this step in order to click through prompts, even though we give the same response every time. If you do change it, and it works ok, i’d love to know!

---

## [Reply #3] J. Colin Cox (@colin.cox)
*Posted: 2024-08-16T19:56:17.661Z*

We’ve got 9 Hamiltons and spend a bit of time walking back and forth between them all to hit enter. This is a great idea!

---

## [Reply #4] partyparrot (@partyparrot)
*Posted: 2024-08-26T14:14:20.340Z*

[@cdm](/u/cdm) [@colin.cox](/u/colin.cox) I’ve edited it via the HSL editor and it works!

The only thing is that it is suggested to power cycle after running daily maintenance, so that part is still manual. [@NickHealy\_Hamilton](/u/nickhealy_hamilton) Is this step actually needed? Is there a way to programmatically restart the instrument?

---

## [Reply #5] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-08-26T15:04:35.496Z*

Power cycling after running maintenance is only required for VANTAGE platforms being run by VoV (any version prior to VENUS 6). This is not required for STAR.

Thanks.

-Nick

---

## [Reply #6] Brad  M. (@Brad)
*Posted: 2024-08-26T19:09:04.898Z*

If you’re able… Sharing is caring

---

## [Reply #7] Huajiang Wei (@Huajiang)
*Posted: 2024-08-27T00:37:38.498Z*

This is a smart idea, and you have to change the timeout setting for MessageBox from infinite to timeout seconds in maintenance hsl.

```
MessageBox(StringTable::Load(IDS::dlgCannotRunWithSimulator),
                 StringTable::Load(IDS::dlgWarningTitle), hslOKOnly | hslExclamation, hslInfinite);
```

but maintenance hsl file is readonly, that you can modify it with hsl editor. The possible way is saving that file to another name, deleting that file with stp file, and then saving it back.

---

## [Reply #8] Gareth Price (@Gareth)
*Posted: 2024-08-27T10:58:52.616Z*

or just go to file properties and untick read only…

---

## [Reply #9] Huajiang Wei (@Huajiang)
*Posted: 2024-08-27T11:21:48.874Z*

The readonly of hsl file was set in .stp file, so you can not change it with file properties.

---

## [Reply #10] Gareth Price (@Gareth)
*Posted: 2024-08-27T12:20:27.655Z*

Sure you can…  

[![image](images/4273_001_3f7761a30b9fa988d4ddc6ff4350668372f6fa93.png)

image545×742 14.2 KB](images/4273_001_3f7761a30b9fa988d4ddc6ff4350668372f6fa93.png "image")

---

## [Reply #11] partyparrot (@partyparrot)
*Posted: 2024-10-18T17:28:00.266Z*

I did exactly this!

---

## [Reply #12] partyparrot (@partyparrot)
*Posted: 2024-10-18T17:30:30.531Z*

Hey Nick,

Is there a way to programmatically power cycle the instrument?  
Have light automation in the home, some via smart plugs, and wondering if something like that could be utilized to remotely/programmatically turn on/off the instrument?

Thanks!

---

## [Reply #13] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-10-18T17:57:36.045Z*

There is no way to do this through VENUS. Unfortunately, there is no guidance I can provide for alternative options.

If powercycling after running daily maintenance is an issue, I would consider upgrading software to VENUS 6.2. This comes with an updated VANTAGE daily maintenance routine which does not require powercycling after running, and also includes an additional channel alignment check, in addition to the existing pressure leak and cLLD checks.

Thanks.

-Nick

---

## [Reply #14] colin wehrhan (@cwehrhan)
*Posted: 2024-10-18T20:31:53.616Z*

Long ago I added the email library to email you on failures of daily maintenance

---

## [Reply #15] Myrto (@TheodoraMyrtoNYC)
*Posted: 2025-12-01T19:21:56.445Z*

Hi [@NickHealy\_Hamilton](/u/nickhealy_hamilton),

Is it possible to generate the Report.xls file in a directory other than **LogFiles**? We manage 15+ systems, and for audit compliance we’d like to save all maintenance files in a single cloud drive location.

---

## [Reply #16] Nick Healy (@NickHealy_Hamilton)
*Posted: 2025-12-01T20:28:44.068Z*

Hi [@TheodoraMyrtoNYC](/u/theodoramyrtonyc),

Unfortunately I cannot provide guidance on making modifications to the daily maintenance HSL code for customizations. The method and libraries install as Hamilton read only in order to prevent inconsistencies between maintenance runs on various instruments and sites, as any outcome that results in an error free run is often used to trigger an on-site service visit from a FSE.

That said, there is no reason you couldn’t generate an internal script/application outside of VENUS to scrape the LogFiles folder of each installation to identify any .xls files whose name indicate that the file is a maintenance results file, and subsequently copy it to your networked cloud drive destination.

If you are running VENUS 6 or more recent, another option would be to use the automatic log cleanup feature supported by the UI to move all contents of the log files into your networked drive location:

[![image](images/4273_001_6b5f14088c8abb2d760dfbcc789a9708da1196aa_2_426x500.png)

image787×922 51.6 KB](images/4273_001_6b5f14088c8abb2d760dfbcc789a9708da1196aa_2_426x500.png "image")

This provides the additional advantage of consistently ensuring the default LogFiles folder for the VENUS installation is of a reasonable size. Given that this folder is actively used by software during runs, extremely large LogFile folder sizes will slow down run time performace.

Thanks.

-Nick

---
