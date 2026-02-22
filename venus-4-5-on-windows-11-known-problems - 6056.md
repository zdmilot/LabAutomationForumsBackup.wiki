# Venus 4.5 on Windows 11 - Known Problems?

- **Topic URL:** https://labautomation.io/t/venus-4-5-on-windows-11-known-problems/6056
- **Topic ID:** 6056
- **Total Posts:** 8

---

## [Question #1] Mykle (@NuggetScientific)
*Posted: 2025-05-19T22:01:13.732Z*

Do we have a shared list of the problems seen when running V4.5 on Win11?  
I know its possible in some situations. I know some librabies need mods to work.  
We are seeing a lot of labs who want W11, but are in validated labs that dont want to go through a re-val on a new Venus.

If we dont have one yet, this thread might be a good place for known confilcts.

---

## [Reply #2] Kate (@TechsupportCLS)
*Posted: 2025-05-20T18:16:34.438Z*

I’m trying to do a fresh install of Venus 4.5 on a windows 11 PC and got the following error after the install:  

[![image](images/6056_001_11f5c1f882729e6dfb65fef4ede52b636faedd51.png)

image378×238 7.08 KB](images/6056_001_11f5c1f882729e6dfb65fef4ede52b636faedd51.png "image")

  
I’ve been advised to uninstall and reinstall. I’m working on that now. Has anyone experience similar issues?

---

## [Reply #3] Luke Witt (@LukeWitt)
*Posted: 2025-05-20T21:52:21.340Z*

I do recall a little bit of fiddling to get the DB issue that [@TechsupportCLS](/u/techsupportcls) mentioned resolved, let me see if I can dig up what I did to fix that! I do all the sim development for methods on a windows 11 VM. I haven’t encountered any issues running methods in simulation, and they port over to the lab instruments that run windows 10 no problem.

Never tried controlling an instrument via the windows 11 VM so I couldn’t speak to how well it functions actually running a robot.

Update: I mentioned a few troubleshooting steps to resolve the DB issue in [this thread](https://labautomation.io/t/venus-downloads-for-dev-work/282/18).

---

## [Reply #4] BrunchTime (@srs)
*Posted: 2025-05-23T15:26:30.950Z*

This can be caused by a lot of things unfortunately. Some common things to check:  
-Do you have full admin access on the account  
-Was the setup rum as admin (right click/run as admin)  
-Was the pc online  
-Was the firewall and AV disabled

---

## [Reply #5] Jacques Blignaut (@Jacques_Blignaut_01)
*Posted: 2025-05-24T13:05:48.598Z*

I know there is some HSL code in EasyPunch standard solution that does not work on older versions of Venus when using Windows 11.  
Specifically the GetDeviceRef() function.  
I received feedback the other day from Hamilton Software Support that this issue has been resolved in Venus 6.2.3

---

## [Reply #6] Kalpesh Gupta (@Kalpesh)
*Posted: 2025-05-27T12:44:20.293Z*

We saw this problem but once we uninstall and install again then it went away

---

## [Reply #7] Kate (@TechsupportCLS)
*Posted: 2025-07-28T22:18:01.948Z*

I reinstalled and manually created/directed the software to the appropriate sql database. It worked.

---

## [Reply #8] dibidave (@dibidave)
*Posted: 2025-11-05T08:42:12.469Z*

I ran into this issue recently but was able to overcome it and am now up and running with Venus 4.5 on a new Windows 11 machine: [PSA: Installing Venus 4.5 on Windows 11 Post-PowerShell 2.0 Deprecation - Hamilton (Venus) - Lab Automation Forums](https://labautomation.io/t/psa-installing-venus-4-5-on-windows-11-post-powershell-2-0-deprecation/6818)

---
