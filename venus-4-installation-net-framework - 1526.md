# Venus 4, Installation .NET Framework

- **Topic URL:** https://labautomation.io/t/venus-4-installation-net-framework/1526
- **Topic ID:** 1526
- **Total Posts:** 12

---

## [Question #1] Florian Werner (@Florian)
*Posted: 2023-05-17T14:20:14.366Z*

Reinstallation or new installation of the Venus Software becomes an adventure every single time. Now I have a freshly set-up Windows 10 system and as always, the installer routine requires .NET Framework 3.5 which is so outdated, it is not even funny. It will not accept any newer versions that are already on the system and should be downward-compatible. Does anybody know a solution to the frequently blocked installation here?

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-05-17T14:37:34.245Z*

[@Florian](/u/florian) - .NET 3.5 can be activated (with an internet connection) as a Windows feature.

![image](images/1526_001_b821f7ca7f4ba4ddfc51f0d83eaa9b274a1ba5cf.png)

I would activate and then re-run the installer.

-Nick

---

## [Reply #3] Florian Werner (@Florian)
*Posted: 2023-05-17T14:59:59.061Z*

Thank you, that helped. However, now I am stuck again at the SQL Server 2014 installation, which seems to be the error that leads to this message in the attached screenshot. I’d rather have it just working.

![Screenshot 2023-05-17 165610](images/1526_001_e455e61e238ab6e85e44d94e814ade4aecb37d8a.png)

---

## [Reply #4] Stefan Golas (@Stefan)
*Posted: 2023-05-17T16:36:01.440Z*

Ive gotten this before, make sure the file exists in the path it’s looking at. Its happened when Ive tried installing from a folder that hadnt been completely copied

---

## [Reply #5] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-05-17T17:10:54.773Z*

Was there a separate error message related to an issue with installation of SQL Server 2014? Or did the installation process seem to be idle on that step before progressing to this error? The SQL Server installation takes a bit of time, so it can seem like the VENUS installer is stalling when it is setting up SQL Server.

If this was the only error message/issue encountered, then I would follow Stefan’s advice, and make sure the file is present in the installation folder location.

Additional guidance for installation and reinstallation issues can be found [here](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Guides%2FQuick%20Guides%2FQuickGuide_VENUS_ReinstallationAndUpgrades.pdf&mode=grid) in the quick guides section of the Hamilton materials share. If you are experiencing SQL installation issues, I would uninstall all SQL server components that may currently exist on the PC before re-running the VENUS installer. There is a section in the linked guide that outlines this.

Hope this resolves the issue.

-Nick

---

## [Reply #6] Florian Werner (@Florian)
*Posted: 2023-05-19T10:45:23.006Z*

Thank you all. What helped resolve the issue was a separate installation of the necessary components (.NET and SQL Server). The automated installation via the Venus installer failed repeatedly.  
I would suggest to uncouple the installers.

---

## [Reply #7] Florian Werner (@Florian)
*Posted: 2023-05-19T14:16:32.644Z*

Well - unfortunately with the manual SQL Server installation the settings don’t match and a connection to the vector DB is not working.How do I configure the SQL Database?

---

## [Reply #8] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-05-19T14:23:43.389Z*

See below for pertinent materials. These and other materials can be found in the [Lab Automation Forum folder](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2).

- [SQL Server Database Manual Installation](https://download.hamiltonsupport.com/wl/?id=RtbHB6V8K01WXgBsmYIYYqiIMMnHnRJF)
- [Quick Guide - Prepare Vector Database](https://download.hamiltonsupport.com/wl/?id=tS3ZF1xFwdJqxzf3RLsRShOo09vsvAEb)
- [Quick Guide - VENUS Reinstallation and Upgrades](https://download.hamiltonsupport.com/wl/?id=H1jkDBhIEVUSBXlfVpiYxNfSoXpRzmgK)

---

## [Reply #9] Florian Werner (@Florian)
*Posted: 2023-05-19T14:26:29.249Z*

Amazing! [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) Thank you!

---

## [Reply #10] John (@Kastronaut)
*Posted: 2024-10-25T20:13:32.934Z*

Hi [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton), I got the exact error message at the bottom of this reinstall guide but am on an active internet connection. Do you have any ideas as to what else I can troubleshoot for this issue?

[![image](images/1526_001_e3c17abdc99dbf6fd6fd42e4ca8b08dacd445662_2_690x480.png)

image727×506 51.5 KB](images/1526_001_e3c17abdc99dbf6fd6fd42e4ca8b08dacd445662_2_690x480.png "image")

---

## [Reply #11] zachary.milot (@zachary.milot)
*Posted: 2024-10-26T00:34:58.486Z*

Hey [@Kastronaut](/u/kastronaut) i had the same issue and this was resolved on our end by fully installing the .NET installation by going to the add/remove windows components tool. The package won’t install right away as this is installed on update so check windows update to see if you need to manually approve the .NET installation

---

## [Reply #12] John (@Kastronaut)
*Posted: 2024-10-29T23:48:20.053Z*

Thanks [@zachary.milot](/u/zachary.milot)! I did check the windows update and still received the same issue. I ended up grabbing an entirely different PC - there were residual Vantage software that could have been causing my subsequent SQL issue after uninstalling/removing all appropriate files, and attempting to re-install.

---
