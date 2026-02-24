# Getting rid of the auto loader

- **Topic URL:** https://labautomation.io/t/getting-rid-of-the-auto-loader/3924
- **Topic ID:** 3924
- **Total Posts:** 4

---

## [Question #1] Megan (@ThomasSimon)
*Posted: 2024-06-28T21:39:20.126Z*

We have inherited a hamilton microlab star, but we’ve gotten constant errors in the initialization step (initialization position of auto load x drive not found or drive blocked). As far as I can tell, we don’t need the autoloader or barcode reader for our usage (basically just a lot of simultaneous 96-well pippetting). I’ve found instructions in the service manual to remove the auto load, but then I get error messages “initialization position of auto load Z drive not found or drive blocked”. Is there something I can change on the software end to tell the robot that we don’t have the autoload anymore?

---

## [Reply #2] Dev Trivedi (@Dev_T)
*Posted: 2024-09-03T17:06:07.715Z*

Hi Thomas,

Have you tried to disable Autoload through Microlab STAR service? You can find it in the settings tab and under Installation configuration, then uncheck the Autoload.

---

## [Reply #3] Jason DesRosiers (@JDesRo)
*Posted: 2024-09-03T17:28:49.515Z*

With the system on, but the run control closed, open the service software and let it connect to the system.

In the Menu go to Settings - Inst. Configuration - Set Configuration  
In the resulting menu click the “NEXT ->” button at the bottom of the window.

Uncheck the “Autoload” selection box.

Now click the “Next ->” button at the bottom until it changes to “Finish”.

Click “Finish”.

It will then write some values to the system.

Cycle the power then run daily maintenance to verify it initializes the system without the Autoload.  

[![cap1](images/3924_001_6e547c5f5308bf8bb77211b7d203b9a4ae5ef699_2_476x500.png)

cap1544×571 66.2 KB](images/3924_001_6e547c5f5308bf8bb77211b7d203b9a4ae5ef699_2_476x500.png "cap1")

  

[![cap2](images/3924_002_e6627042fd61f1cf36cfc93e2444e29fed635f09_2_484x500.png)

cap2541×558 53.4 KB](images/3924_002_e6627042fd61f1cf36cfc93e2444e29fed635f09_2_484x500.png "cap2")

---

## [Reply #4] Mykle (@NuggetScientific)
*Posted: 2024-09-03T18:50:29.294Z*

Could also be as simple as something blocking the AutoLoad. We saw a set screw last week causing the same error.  
See if you can slide the AL by hand left/right w the power off. if not, check to see if a tip or cap or screw is blocking it.

---
