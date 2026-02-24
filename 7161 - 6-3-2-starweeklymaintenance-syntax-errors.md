# 6.3.2 StarWeeklyMaintenance Syntax Errors

- **Topic URL:** https://labautomation.io/t/6-3-2-starweeklymaintenance-syntax-errors/7161
- **Topic ID:** 7161
- **Total Posts:** 5

---

## [Question #1] Devin (@djunk)
*Posted: 2026-01-21T23:54:27.769Z*

I have installed Venus 6.3.2 on one STAR within my fleet. The other STARs are running on 6.0.3. We have had no issues running any of our methods on the 6.3.2 STAR. However, when I try to run Weekly or Daily STAR maintenance, I get this syntax error:

This command is called multiple times and has a “too many arguements” error: `MtcLib::MoveRight(ML_STAR, instrumentNr);`

This same .hsl file can run on 6.0.3. My only explanation is that perhaps the new version of Venus needs a new Weekly/Daily Maintenance file? If this is the case, the new maintenance hsl’s may have been lost as I use a cloud to sync my method files across my fleet.

Has anyone had this same issue and resolved it? Is my operating theory possible?

\*Not to add to the confusion but i also find it weird that the “MoveRight” command in the .hsl file has two arguments but the “MoveLeft” command has one.

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2026-01-22T15:07:49.452Z*

Hi [@djunk](/u/djunk),

Based on this information, it sounds like the maintenance method files for version 6.3.2 were overwritten by the files from your 6.0.3 systems. When using file syncing across multiple systems and multiple versions of VENUS, it is suggested to exclude any default VENUS files that are placed during install. This is to avoid situations such as this when modifications are made to these files in later versions of VENUS. Similarly, when exporting/importing methods between versions of VENUS, it is recommended to exclude default VENUS files (a toggle available during the process) to avoid such issues.

To fix your current setup and avoid potential future issues caused by file overwriting, I suggest one of the following:

1. Uninstall v6.3.2, delete the Hamilton folder (if still present) then reinstall v6.3.2. The files found in the Hamilton folder at that point should be considered the default files excluded from file syncing. Make a backup of the folder, setup syncing exclusions, then sync.
2. Install v6.3.2 on a PC without a VENUS install, then copy the Hamilton folder from that PC over to the v6.3.2 PC with the error, overwriting any currently existing files.

If you only sync specific folders in the Hamilton folder, then you can focus on just those when considering the above steps.

As for the MoveRight vs. MoveLeft note, this coincides with the syntax error you’re receiving. The v6.0.3 Maintenance Method is calling a MoveRight command with two arguments, but the v6.3.2 Maintenance Library it references was updated to use a MoveRight command with only one argument, leading to a “too many arguments” syntax error.

Thank you,  
Dan

---

## [Reply #3] Devin (@djunk)
*Posted: 2026-01-22T17:48:31.373Z*

Thanks for the reply. This makes sense. I was surprised to have issues with this going from v6.0 to v6.3, but not have issues going from v4 to v6. Is there a way I can be provided the hsl/stp for the daily/weekly maintenance scripts?

---

## [Reply #4] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2026-01-22T19:55:11.872Z*

Hi [@djunk](/u/djunk),

You can download those files from this [link](https://download.hamiltonsupport.com/wl/?id=GZxNvxk0o3N72gxvA9Th7AxdWYbzHNSJ).

Thank you,  
Dan

---

## [Reply #5] Devin (@djunk)
*Posted: 2026-01-22T23:01:57.030Z*

This fixed all the issues. Thank you, Dan. God bless. ![:folded_hands:](https://labautomation.io/images/emoji/twitter/folded_hands.png?v=14 ":folded_hands:")

---
