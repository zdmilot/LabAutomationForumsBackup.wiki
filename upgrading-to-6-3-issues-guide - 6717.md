# Upgrading to 6.3 Issues/Guide

- **Topic URL:** https://labautomation.io/t/upgrading-to-6-3-issues-guide/6717
- **Topic ID:** 6717
- **Total Posts:** 5

---

## [Question #1] hoai nguyen (@chips-a-hoai)
*Posted: 2025-10-14T21:11:32.128Z*

There’s a lot of separate post on upgrading to Venus 6.3. I figure it’s best to consolidate all the issues that everyone is running into while making the upgrade.

First issue is HSLExtension library where it’s doing some kind of circular reference and that breaks Venus 6.3.  
![Screenshot 2025-10-14 125328](images/6717_001_fa5f6c0ea013e44df84c5986e11789e801622eb8_2_690x48.png)  
Simple fix, install a newer version using HSLExtension.Setup\_v1.1.0.zip or newer

Second issue that I am running into is the CPAC Inheco Library. It’s successfully connecting to the controller, however fails to set and start temperature.  

[![Screenshot 2025-10-14 141033](images/6717_002_dff7718439255cdcfdcbafe3f1f557d7a30fa00d_2_690x79.png)

Screenshot 2025-10-14 1410331267×146 35.8 KB](images/6717_002_dff7718439255cdcfdcbafe3f1f557d7a30fa00d_2_690x79.png "Screenshot 2025-10-14 141033")

  
[@DanHartman\_Hamilton](/u/danhartman_hamilton) [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)  
is there a newer library for the Inheco CPAC?

---

## [Reply #2] hoai nguyen (@chips-a-hoai)
*Posted: 2025-10-14T21:17:05.416Z*

Also Heater Shaker Library isn’t working.  

[![Screenshot 2025-10-14 141649](images/6717_001_2bf82ef368c80edd77ebab504db1f3cc82b16505_2_690x79.png)

Screenshot 2025-10-14 1416491291×148 42.8 KB](images/6717_001_2bf82ef368c80edd77ebab504db1f3cc82b16505_2_690x79.png "Screenshot 2025-10-14 141649")

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-10-14T22:20:46.144Z*

Those libraries are all compatible with VENUS 6.3 so something else must be happening with your setup. It may be best to get you in touch with local support to troubleshoot and then we can report back with the solution once it’s better understood. Let me know if you need help getting in contact with them.

---

## [Reply #4] hoai nguyen (@chips-a-hoai)
*Posted: 2025-10-14T22:33:18.423Z*

That would be great. Can you DM me my local support rep? Thanks Eric.

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-10-15T14:50:01.672Z*

They should be in contact with you now!

---
