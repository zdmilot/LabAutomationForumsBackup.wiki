# How to install Venus 6.3 on Macbook M Chipset

- **Topic URL:** https://labautomation.io/t/how-to-install-venus-6-3-on-macbook-m-chipset/6742
- **Topic ID:** 6742
- **Total Posts:** 10

---

## [Question #1] hoai nguyen (@chips-a-hoai)
*Posted: 2025-10-20T18:12:23.229Z*

I finally got it to work! I’ve attempted this many times, but this is the first time I’ve gotten it to work. I haven’t done extensive testing, but I will primarily use this for creating scripts. Here are the screen shot of it working:  

[![Screenshot 2025-10-20 at 10.48.04 AM](images/6742_001_97fb7d8750955701765f702e1a804c20fb898d03_2_690x325.jpeg)

Screenshot 2025-10-20 at 10.48.04 AM1920×907 121 KB](images/6742_001_97fb7d8750955701765f702e1a804c20fb898d03_2_690x325.jpeg "Screenshot 2025-10-20 at 10.48.04 AM")

  

[![Screenshot 2025-10-20 at 10.50.05 AM](images/6742_002_4ec47b31be0e7bcacff41b500d8511c1314d6c26_2_690x401.jpeg)

Screenshot 2025-10-20 at 10.50.05 AM1920×1118 260 KB](images/6742_002_4ec47b31be0e7bcacff41b500d8511c1314d6c26_2_690x401.jpeg "Screenshot 2025-10-20 at 10.50.05 AM")

My setup: (reboot windows after each install)  
Install Parallels Desktop with Windows 11  
[Install Microsoft .Net 3.5](https://www.microsoft.com/en-us/download/details.aspx?id=21)  
Install [SQL2022 Express](https://github.com/jimm98y/MSSQLEXPRESS-M1-Install/tree/main/src/Scripts) using GitHub .bat file (Run as Administrator)

Check LocalHost DB:  
-Open powershell  
-Execute: Get-Service | Where-Object {$*.Name -like “MSSQL\*” -or $*.Name -like “SQL\*” } | Select-Object Name, Status

- it should show:

MSSQL$SQLEXPRESS Running  
SQLWriter Running

-Execute: Get-ChildItem ‘HKLM:\SOFTWARE\Microsoft\Microsoft SQL Server\Instance Names\SQL’  
-That should give you the name of your server: SQLEXPRESS MSSQL16.SQLEXPRESS

Install Venus 6.3:  
-unchecked the SQL Database since I will be connecting it to a separate DB  
-check the other box to create shortcuts for all the other software (method editor, run edititor, etc)

Open Hamilton System Configurator  
-Turn on Vector Database  
-Edit Vector Database Connection  
-Server should be LOCALHOST\SQLEXPRESS  
-Click on “Prepare Server”  
-Check “Trusted Connection: Yes” → OK  
-Under Login Setting Check Yes for Trusted Connection

Happy scripting!

---

## [Reply #2] Mykle (@NuggetScientific)
*Posted: 2025-10-20T21:38:47.923Z*

Very cool!

---

## [Reply #3] Me (@luisvillaautomata)
*Posted: 2025-10-20T23:15:40.257Z*

Beautiful ![:heart_eyes:](https://labautomation.io/images/emoji/twitter/heart_eyes.png?v=14 ":heart_eyes:")

---

## [Reply #4] Thomas Lessinger (@Dr_TL)
*Posted: 2025-10-22T17:52:38.751Z*

Do you know if it also working for M2/M3/M4? Anything else that might prevent it from working on a MacBook air M4? I have 6.2 and is not successful with the above. I have no option to deselect the installation of the SQL server. Do you have that with 6.3?

Thanks!!!

---

## [Reply #5] colin wehrhan (@cwehrhan)
*Posted: 2025-10-22T20:20:43.156Z*

Unanswered but others have had issues with 6.2 us included:

![](images/6742_001_3293_2.png)
[Windows 11 with Venus 6.2 installation errors](https://labautomation.io/t/windows-11-with-venus-6-2-installation-errors/6584)

> Hi,
> We recently upgraded our PC from Windows 10 → Windows 11. On this PC we had Venus 6.2 that was fully operational with windows 10 .
> Our windows 11 build is: Version 10.0.26100 Build 26100
> Our Hamilton installer is: Version": "6.2.1.4015
> Post update of Windows 11 we received an SQL database error when trying to run methods:
> [[image (2)]](images/6742_002_6920255b682e49362aa3e3395c296ca37d5b953c.png "image (2)")
> Recognizing this as a “bad” install we decided to uninstall Venus, run the Hamilton wipe tool, and clean the registries/SQL database of anything Hamilto…

---

## [Reply #6] hoai nguyen (@chips-a-hoai)
*Posted: 2025-10-23T15:49:30.684Z*

It should work on all M chipset. I would not see why it wouldn’t unless the CPU architecture changed. Try it and report back if you run into any errors.

---

## [Reply #7] hoai nguyen (@chips-a-hoai)
*Posted: 2025-10-23T15:52:14.986Z*

Also, I just found out that Microsoft officially supports SQL server for ARM based chipset. You can download SQL Server 2025 that is available now as a “Preview”. You can try that as well.  
[LINK](https://www.microsoft.com/en-us/evalcenter/evaluate-sql-server-2025)

---

## [Reply #8] Thomas Lessinger (@Dr_TL)
*Posted: 2025-11-13T11:07:54.177Z*

Hi. I can confirm that Venus 6.3 will work and will be installed on the MacBook (in parallells) without any issues. This would not work with 6.2

---

## [Reply #9] hoai nguyen (@chips-a-hoai)
*Posted: 2025-12-01T17:11:12.592Z*

I just tried installing this on an M4 Max chipset and the commands were slightly different for the powershell to grab the server name:  
-Get-Service | Where-Object { $\_.Name -like ‘MSSQL\*’ }

Also tried using the official Microsoft SQL Server and the connection string is just “LOCALHOST” instead of “LOCALHOST\SQLEXPRESS”

---

## [Reply #10] Ivy (@IvyStreeter)
*Posted: 2025-12-12T03:04:11.945Z*

Adding that instead of the code:  
Get-ChildItem ‘HKLM:\SOFTWARE\Microsoft\Microsoft SQL Server\Instance Names\SQL’

Using this provided the server name:  
Get-ItemProperty -Path ‘HKLM:\SOFTWARE\Microsoft\Microsoft SQL Server\Instance Names\SQL’

---
