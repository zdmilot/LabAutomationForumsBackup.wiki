# Venus 4 - Reinstallation Error (Win 10)

- **Topic URL:** https://labautomation.io/t/venus-4-reinstallation-error-win-10/3111
- **Topic ID:** 3111
- **Total Posts:** 10

---

## [Question #1] Kent Quickstad (@HamiltonAndCheeseSandwich)
*Posted: 2024-03-04T20:42:27.393Z*

Hi All,

Earlier this week, I suddently was unable to run Method Editor.exe (v4). The process was not showing in Task Manager, and I doublechecked that antivirus software was not blocking the application. To troubleshoot, I went through the steps for uninstalling Venus as noted in the “Remove Hamilton Software” pdf.

Currently, I’m experiencing the error “**Hamilton Cannot Legalize Installation**” when running the Venus 4 installer. Note: I’m running the installer with administrator rights in Windows 10. The installer is being run from the .iso, version 4.5.0.5217:  
![image](images/3111_001_a5b264a8a6cf8f753daaa60f485254f0a43fdc7f.png)

Has anyone encountered the Cannot Legalize Installation error during installation? Is there a more detailed log file that I might be able to share to narrow down the issue?

I greatly appreciate any help with this,  
-Kent

Edit: Here is the exact error generated during installation:  
![image](images/3111_002_d39b8b1a4983e2c43320a9f3828af2761a706cda.png)

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-03-04T21:15:03.418Z*

Hi Kent,

Could you post the installation log file? After a failed installation attempt it should prompt to open the log file. You can upload the file [here.](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=User%20Created%20Content&mode=grid)

Otherwise it can be found in:  
C:\Users\**YourWindowsUserID**\AppData\Local\Temp

You will need to enable viewing of hidden files to access this folder.

Thanks.

-Nick

---

## [Reply #3] Kent Quickstad (@HamiltonAndCheeseSandwich)
*Posted: 2024-03-04T21:46:50.724Z*

Hi Nick,

Thanks for the reply! The error screen unfortunately didn’t prompt me directly to the log file.

Edit: I was able to upload here in the password-protected folder: [Hamilton :: The requested file requires a password.](https://download.hamiltonsupport.com/wl/?id=ztUaBHqQBnYresCYx5l1CG5rosE3ToFQ&mode=grid)

Log files are saved in “VenusInstallationLogFiles.zip”

Thanks,  
Kent

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-03-05T15:41:31.334Z*

Hi Kent,

Looking through the logs, it seems that SQL server, prerequisites, Phoenix (base VENUS SW components) and the ML\_STAR driver components all installed correctly.

It could be possible that the installer isn’t failing until it gets to the very end of the process (asking for additional labware options to be installed etc) when it installs the ‘support software’ package.

Despite the error message, did the installation process yield a HAMILTON folder or any desktop icons? If so, then the support SW installation can be launched from method editor to complete the installation process.

If not we can take a step back and I can provide instructions for a full SW wipe prior to another reinstallation attempt.

Thanks.

-Nick

---

## [Reply #5] Kent Quickstad (@HamiltonAndCheeseSandwich)
*Posted: 2024-03-05T19:43:43.425Z*

Hi Nick,

Thanks for the continued support. I’ve found that I’m missing some of the uninstall files for these Hamilton extensions/libraries. I wonder if these may be preventing a “clean” installation of Venus?  

[![image](images/3111_001_a78c088647b587c278b293636fde5c557383e9aa.png)

image474×590 19.7 KB](images/3111_001_a78c088647b587c278b293636fde5c557383e9aa.png "image")

You’re correct that the installation process yields the HAMILTON folder and desktop icons. The only program that will not run is Method Editor.

I’ll let you know when I have all the extensions uninstalled and I try one more attempt of a reinstallation.

Thanks,  
Kent

---

## [Reply #6] Kent Quickstad (@HamiltonAndCheeseSandwich)
*Posted: 2024-03-05T20:22:32.314Z*

Hi Nick,

Update: I think I’ll need the instructions for a full SW wipe since I can’t run method editor to launch the support SW.

Thanks,  
Kent

---

## [Reply #7] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-03-06T16:57:15.128Z*

Hi Kent,

You can find full instructions here:

<https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Guides%2FQuick%20Guides%2FQuickGuide_VENUS_ReinstallationAndUpgrades.pdf&mode=grid>

Note that these steps (in addition to complete removal of SQL server 2014 and its components) are of key importance

[![image](images/3111_001_b92197ed2359bb1dfbb6f012c52fd50143642909_2_517x369.png)

image863×617 149 KB](images/3111_001_b92197ed2359bb1dfbb6f012c52fd50143642909_2_517x369.png "image")

[Link to Hamilton SW removal tool](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20GUIs%20and%20Tools%2FRemoveHamiltonSoftware.zip&mode=grid)

If you encounter further issues after following the above process, it would be prudent to get you in touch with local support as troubleshooting installation issues remotely over the forum would become less efficient.

Let me know how it goes. Thanks.

-Nick

---

## [Reply #8] Kent Quickstad (@HamiltonAndCheeseSandwich)
*Posted: 2024-03-07T23:19:15.350Z*

Hi Nick,

Thanks for the instructions. I should have prefaced my post with the fact that I’ve been running the Hamilton Clean Tool before my reinstallation attempts. I may try asking the IT group if they can revert my PC back to a known safe restore point.

Thanks for your help,  
Kent

---

## [Reply #9] Raji (@Raji)
*Posted: 2025-06-09T17:08:47.970Z*

Hi there!  
I am getting the same exact error as in ur screenshot stating cannot legalize corrupt installation file. Used the hamilton clean tool and followed the instructions for complete Venus uninstall before attempting to re-install again but still same error. How did you resolve your error?

---

## [Reply #10] Kent Quickstad (@HamiltonAndCheeseSandwich)
*Posted: 2025-06-09T17:24:29.397Z*

Hi Raji,

I had to reimage the PC and then reinstall Venus 4 from scratch. After messing with registry key edits, Hamilton clean tool, etc, nothing was successful in resolving the error. I would be interested in root cause if you do find out.

---
