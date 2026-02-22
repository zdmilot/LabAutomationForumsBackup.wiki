# PSA: Installing Venus 4.5 on Windows 11 Post-PowerShell 2.0 Deprecation

- **Topic URL:** https://labautomation.io/t/psa-installing-venus-4-5-on-windows-11-post-powershell-2-0-deprecation/6818
- **Topic ID:** 6818
- **Total Posts:** 5

---

## [Question #1] dibidave (@dibidave)
*Posted: 2025-11-05T08:40:39.511Z*

Hi Y’all,

I just lost some time getting Venus 4.5.0.5217 up and running on a Windows 11 machine, so I thought a short PSA might be helpful.

In brief, the problem is:

- Venus 4.5 requires Microsoft SQL Server 2014
- Microsoft SQL Server 2014 requires PowerShell 2.0
- PowerShell 2.0 was deprecated in Windows 11 version 24H2 in August 2025

Hence: if you try to install Venus 4.5 on a current (as of November 2025) Windows 11 PC, it won’t work. There are error messages that point you to part of the solution but I figured I’d sum up the solution here in a few quick steps:

*Caveat: I have no sense of the security risks of re-enabling PowerShell 2.0; proceed at your own risk*

1. Download and extract ps2DLC.zip from this [Microsoft Support thread](https://support.microsoft.com/en-us/topic/powershell-2-0-removal-from-windows-fe6d1edc-2ed2-4c33-b297-afe82a64200a). (Backup link for the file here in case Microsoft stops supporting it: [ps2DLC.zip](https://imyoo-public.s3.us-west-1.amazonaws.com/ps2DLC.zip))
2. Open PowerShell **as Administrator**
3. Run `Set-ExecutionPolicy Unrestricted`
4. In PowerShell, navigate to the previously extracted ps2DLC folder
5. Run `.\loadGAC.ps1`
6. Run `Set-ExecutionPolicy Restricted`

Now the SQL Server 2014 installer bundled with Venus 4.5 should work.

---

## [Reply #2] Harley  (@harleyk)
*Posted: 2025-11-06T13:36:19.949Z*

These kinds of posts are so helpful. Thank you for posting, [@dibidave](/u/dibidave) . It’s rare that someone finds a solution and writes about it. You’ve saved cumulative hours.

---

## [Reply #3] Gregory Lee (@gregthelee)
*Posted: 2025-11-19T21:51:28.394Z*

My solution was to just install Microsoft SQL Server 2019 Express and point Venus 4.5 to this server. It’s slightly more complicated on the setup, since you’ll need to perform a manual setup/installation of the server, but it’s not as bad as living without an “undo” button on a certain program.

You’ll want to use the Hamilton SQL Server Database Manual Installation v1 1 document as reference.

---

## [Reply #4] Robert Kaptur (@rkaptur)
*Posted: 2026-01-15T14:06:28.926Z*

Thanks [@gregthelee](/u/gregthelee). I couldn’t re-enable PowerShell 2.0 on my machine and had to go with your solution instead. Works perfectly!

---

## [Reply #5] Gregory Lee (@gregthelee)
*Posted: 2026-01-26T18:03:33.699Z*

Just in case anyone needs the “SQL Server Database Manual Installation v1” pdf; Eric posted it in the “Hamilton Guides” found [here](https://download.hamiltonsupport.com/wl/?id=0ts3hRwB1mOl6wRxcuqPxs812TSHeXOk).

And when you install SQL Server 2019 Express Edition, be sure to choose “Custom”.

---
