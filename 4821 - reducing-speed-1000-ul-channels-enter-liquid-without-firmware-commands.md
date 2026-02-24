# Reducing Speed 1000 uL Channels Enter Liquid without Firmware Commands

- **Topic URL:** https://labautomation.io/t/reducing-speed-1000-ul-channels-enter-liquid-without-firmware-commands/4821
- **Topic ID:** 4821
- **Total Posts:** 6

---

## [Question #1] VantageHandler (@VantageHandler)
*Posted: 2024-11-02T20:34:49.313Z*

I’m trying to carefully aspirate liquid off of a cell pellet and am concerned the speed at which the tips enter the liquid may be causing a disturbance.

Swap Speed seems to do this for the removal of the tips from the liquid, but not for entering.

I’ve seen a solution to this issue utilizing firmware commands, but is there any native way to do this in Venus?

---

## [Reply #2] Stefan Golas (@Stefan)
*Posted: 2024-11-02T21:24:48.898Z*

It would be very useful if Venus had a validated motion control library that changed the speed of channel and iSWAP movements through firmware commands like that

---

## [Reply #3] zachary.milot (@zachary.milot)
*Posted: 2024-11-02T22:56:07.842Z*

As far as I know this would be a firmware command which you would toggle on before pipetting and off after. This would def be useful to have if this is something anyone with Hamilton could help out with that could be a great addition for our applications as well!

In the meantime you could turn off the Speed Up cLLD flag in settings but this is way too global of a change to be a permanent solution. Another “hack”, albeit very very resource intensive is using the star pipetting tools in a loop with a set timer delay each time you go down in Z.

Funny enough the inverse problem is present if you don’t power cycle a vantage after daily maintenance the pipetting tips move super slow in the Z direction globally.

Hamilton has the firmware switch for the carrier in and out, so it would be great to have this as a switch in the firmware as well.

---

## [Reply #4] Jason DesRosiers (@JDesRo)
*Posted: 2024-11-03T15:28:57.482Z*

What you might try doing is building a custom aspirate sub-method using firmware commands that

1. assigns a slower LLD search speed to the LLD detection step
2. slower submerge speed
3. standard aspirate
4. finally the slow retract.  
   Seems like a bit of work but you only really have to do it one time.

There are ways to do all of this using firmware commands but some of the parameters passed to the system via the standard steps are not exposed to the users. Case in point.

[![image](images/4821_001_494517335d54f4e7f0c4efae9b7ea39e5d1112df.png)

image784×140 12.8 KB](images/4821_001_494517335d54f4e7f0c4efae9b7ea39e5d1112df.png "image")

Also I don’t see anything in any of the firmware commands about the speed between the LLD detection and the move to the submerge depth.

If you want that fine of control you’ll need to generate your own sub-methods using a combination of firmware commands.

---

## [Reply #5] Jason DesRosiers (@JDesRo)
*Posted: 2024-11-03T15:32:47.270Z*

100%. Or a “Step builder” that allows you modify “ALL” of the available parameters for any given step and save them for future use. Much like the liquid classes.

---

## [Reply #6] tarun.chapman (@tarun.chapman)
*Posted: 2024-11-04T16:02:40.022Z*

I might be misinterpreting your needs, but there is a native command to drop the Tip Tracking Speed, which affects tip tracking in both aspirate and dispense steps. It doesn’t control how fast it enters the liquid, but controls how fast it moves down during aspiration, and has a resolution of 1/100th of the default speed.

---
