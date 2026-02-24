# Tip throw off count

- **Topic URL:** https://labautomation.io/t/tip-throw-off-count/2811
- **Topic ID:** 2811
- **Total Posts:** 9

---

## [Question #1] Kate (@TechsupportCLS)
*Posted: 2024-01-22T17:49:39.361Z*

Hi,

I work in a high-throughput lab with many Hamiltons. In an effort to improve maintenance on the Hamiltons I want to integrate checking the tip throw off count into the monthly PM so that our service technician can be alerted to change the stop disks and O-rings.

I know this can be checked with the Star service software, but I would like to make a method that checks and generates a dialogue box or trace file with the values so that operators can run it easily along with their weekly maintenance.

Is there a library that allows me to read instruments for checking tip throw off counts?

Thank you

---

## [Reply #2] bowlineknot (@bowlineknot)
*Posted: 2024-01-22T19:24:40.109Z*

Just to add on. If you are able to get a tip throw off count and do an evaluation, count>X then send an email to internal service technician/group email. Bonus points if you have jira setup to listen in on the email and generate a jira ticket automatically.

---

## [Reply #3] Roooo (@Roooo)
*Posted: 2024-01-23T05:47:09.566Z*

The P#RV command, where # is the channel number will return a string with counts for pick-ups, ejects, aspirations, and dispenses. You’ll just need to parse out the numbers from the string.

---

## [Reply #4] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-01-25T15:14:18.012Z*

Hello [@TechsupportCLS](/u/techsupportcls),

I put together a sub-method library (SMT) that will allow input of a pipetting device and channel number then returns its cycle counters for Tip Pick Up, Tip Eject, Aspirate, and Dispense. The package file can be downloaded at this [link](https://download.hamiltonsupport.com/wl/?id=kmx1MDoMD3JIRtTxO1ZN7aMPlUvsgfeW). The package file will import a demo method called “Get Pipette Cycles Demo.med” to the “HAMILTON\Methods\Library Demo Methods” folder, and the SMT “Pipette Cycles.smt” to the “HAMILTON\Library\STAR Tools\Resources\SubMethods” folder. It is designed to detect the instrument type (VANTAGE vs. STARline) and adjust accordingly. Note that in simulation mode it will return default values of “100” for all counters. See the “GetPipetteCycles” function description for more information on the required parameters:

[![image](images/2811_001_2fc35a5d7153ebd212e418948503bce555918e7d.png)

image729×376 18.1 KB](images/2811_001_2fc35a5d7153ebd212e418948503bce555918e7d.png "image")

Thank you,  
Dan

---

## [Reply #5] Kate (@TechsupportCLS)
*Posted: 2024-01-25T16:56:38.973Z*

Oh wow. Thank you so much! I have been reading through libraries trying to get something working. I’m going to learn so much from this!

---

## [Reply #6] Kate (@TechsupportCLS)
*Posted: 2024-01-25T17:59:26.777Z*

Do you know where I could find the library file HSLSchedCCLib.hs\_ ?

I have installed most of the libraries from the repository here, and I have not come across this file.

---

## [Reply #7] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-25T18:22:25.891Z*

You can remove it - it tags along when you export a method and have scheduler software installed.

---

## [Reply #8] Kate (@TechsupportCLS)
*Posted: 2024-01-25T18:42:11.275Z*

Thank you!

---

## [Reply #9] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-01-26T14:18:45.837Z*

Apologies for the extraneous library. I’ve updated the package file at the same link to no longer include the scheduler library.

Thank you,  
Dan

---
