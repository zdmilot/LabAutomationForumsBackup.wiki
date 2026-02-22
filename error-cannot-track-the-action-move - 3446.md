# Error: Cannot track the action move

- **Topic URL:** https://labautomation.io/t/error-cannot-track-the-action-move/3446
- **Topic ID:** 3446
- **Total Posts:** 3

---

## [Question #1] Wes (@Wes)
*Posted: 2024-04-16T19:06:26.357Z*

Hi, has anyone seen this error before: The error description is: Cannot track the action move. (Cannot update labware data (An error occurred while running Vector. The error description is: Cannot execute query. (Database ‘HamiltonVectorDB’ is being recovered. Waiting until recovery is finished.) (0x60 - 0x10 - 0x8))) (0x61 - 0x6 - 0x53) (0x0 - 0x0 - 0x4005) ?

I could not replicate the error and was trying to identify the root cause.

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-04-17T19:27:34.997Z*

Hi [@Wes](/u/wes) ,

These kinds of errors are usually a result of the SQL database starting to fail. Typically, when this happens it requires reinstallation of the SQL server. What version of Venus do you have installed?

There are a few items you can check that might help the database.

1. See if you have any databases still connected. This can happen if a run is aborted or closed before it finishes cleaning up on its own. You can tell if you have databases still connected by opening up the **VectorDatabaseManager** in the Bin folder.

![image](images/3446_001_02f26169e8d7a12bcf58eb4eaf86c0b7d7aae8fe.png)

If the database is still attached, it will look like this and you can simply detach it:  

[![image](images/3446_002_caee08173e330d0c25f28af980b8dad8edc61605.png)

image896×1005 116 KB](images/3446_002_caee08173e330d0c25f28af980b8dad8edc61605.png "image")

2. Double check to make sure your log folder is not getting too full. Ideally you would want to keep this folder under 2GB. If it is much higher than that, I would recommend archiving the folder to another location. Make sure to detach all the databases first before archiving the folder!

---

## [Reply #3] Wes (@Wes)
*Posted: 2024-04-18T13:24:12.178Z*

Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton),

Thank you for the response! I believe we have Venus 4 installed on this system. I’ll try the suggestions you had made.

Thanks again!

---
