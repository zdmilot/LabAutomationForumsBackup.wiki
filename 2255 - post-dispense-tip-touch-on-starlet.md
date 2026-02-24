# Post dispense tip touch on starlet

- **Topic URL:** https://labautomation.io/t/post-dispense-tip-touch-on-starlet/2255
- **Topic ID:** 2255
- **Total Posts:** 10

---

## [Question #1] Thomas  (@tbever)
*Posted: 2023-10-03T04:23:56.287Z*

Is it possible to perform a post-dispense tip touch against labware? I’m trying to eliminate bubbles but I’m finding that the side touch option brings the tip down against the labware a little too close. I’m concerned that friction between the tip/tube will cause it to pull out of the rack when the tips retract. I’ve strayed away from enabling the touch off feature because that is recommended for volumes under 5ul. I haven’t explored tweaking the liquid class or dispensing from a fixed height from bottom yet but am willing to explore those options if that’s the best approach to take.

---

## [Reply #2] Anatoly Myaskovsky (@thetoly)
*Posted: 2023-10-03T12:40:42.467Z*

I found the co-re 96 head move function useful for this type of behavior after the dispense step…  
![tip_touch_bottom](images/2255_001_f92108f6979d051e1c7b6ff0e74233ca2282a8a2.jpeg)

---

## [Reply #3] Thomas  (@tbever)
*Posted: 2023-10-03T17:26:41.993Z*

[@thetoly](/u/thetoly) Thanks for pointing that out. I didn’t think to look in the system configuration to see if that step was visible. It wasn’t.

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-10-03T19:58:07.054Z*

Hello,

For the default side touch, which is more of a side dispense, you can adjust the distance in x and the height at which the side touch occurs. These parameters are in the labware’s container file.

See below for the settings in the VENUS 6 labware editor.

![image](images/2255_001_f2d2d5654dabe3a4e254150a4e54760d4ed5e124.png)

And then for VENUS 5 and below:

![image](images/2255_002_fda7cccba3132cc324ca232fac0d65255c580dbc.png)

There are some other options to wick off bubbles. If you know the volume, you can also go to a fixed height dispense and turn off following so the end of the tip is submerged in liquid by the end of the dispense. So you’re essentially creating a surface empty mode even when going into an empty tube/well.

Is this for the independent channels or the MPH96?

---

## [Reply #5] Thomas  (@tbever)
*Posted: 2023-10-04T14:59:39.137Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) Thanks for the additional info. This is for independent channels. I wasn’t aware of that setting in the labware container file. Would the position of the retraction motion return to the container center? We are using 1000ul tips to dispense into a tube rack where the tube diameter is relatively small. I’m worried that if the tips retract too closely against the side wall the friction will cause the tube to be plucked out of the rack.

---

## [Reply #6] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-10-04T16:03:04.949Z*

It does not return to the center. The channel will go down to the touch-off z-height specified, then moves over to the right, dispense, and then moves up.

If you are concerned about tube lift-up, you can adjust the distance in the x so it isn’t pressed so hard against the tube. I have found this side touch mode to be sufficient in most cases. If you run into issues though, let us know and we can find another approach!

---

## [Reply #7] Anatoly Myaskovsky (@thetoly)
*Posted: 2023-10-04T16:25:31.042Z*

with using the 1000uL tips a side touch against labware for the tip maybe more difficult than a touch off from bottom, similarly to the 96 head move above there is the function for the channel move as well (we have not used this but it seems to behave similarly:

[![image](images/2255_001_21260ff808d747731405a35cfa3902c56164a269.png)

image762×408 33.7 KB](images/2255_001_21260ff808d747731405a35cfa3902c56164a269.png "image")

---

## [Reply #8] Nat (@Nat)
*Posted: 2024-02-21T16:58:45.921Z*

Hello Eric,

This is an old post but is relevant to my question: is there a way to program so that its side touches to the left instead of the right (Venus 4)? I ask this because there are some positions on my deck where the 96 head cannot move anymore further to the right side.

---

## [Reply #9] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-02-21T18:08:31.200Z*

It is restricted to a positive x-movement so to the right. Max distance is 4.5mm.

---

## [Reply #10] Nat (@Nat)
*Posted: 2024-02-21T18:19:08.070Z*

Thank you Eric for the clarification!

---
