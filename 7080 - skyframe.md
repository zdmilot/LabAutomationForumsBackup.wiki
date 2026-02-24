# Skyframe

- **Topic URL:** https://labautomation.io/t/skyframe/7080
- **Topic ID:** 7080
- **Total Posts:** 5

---

## [Question #1] MSMDG (@MSMDG)
*Posted: 2026-01-08T13:07:40.996Z*

Hi there,  
Has anyone have any experience with Skyframe modules?

1. I’ve noticed that picking up Skyframe modules with an iswap results in an error of “Labware too high” while with the core gripper is ok.
2. Also when skyframe modules (with 50ul filter tips) are stacked I can only teach/adjust location of the bottom skyframe module (can only be done with a single pipette), I cannot select the top module. I would like to use skyframe modules on top for picking up tips directly with a 96 head.

Thank you!

---

## [Reply #2] bowlineknot (@bowlineknot)
*Posted: 2026-01-08T19:08:18.093Z*

Oh wow, that’s something new I haven’t seen before. When were they released? Would of been super nice to have know this was a solution for filtered tips.

1. Not sure, might be that for the iswap it is too tall for it to pick up and traverse across the deck. Maybe try a lower grip height for iswap?
2. For stacked labware, I think you have to teach the bottom most one. Does the 96 head error when picking up tips on the top module? Or you have to move the skyframe modules to another position and then pick up?

---

## [Reply #3] MSMDG (@MSMDG)
*Posted: 2026-01-09T06:33:34.989Z*

Hello, I think they came out around 2022-2023 but not entirely sure.

1. I thought to try something like this as well, with iswap minimum Grip Height acceptable is 25mm or labware is too high
2. Yes you are correct. It does not error but would like to teach with the head to better adjust for the head better rather the other way around. Another way I thought (long way around) was to make a mock teaching with non stacked skyframe modules, and then transfer the the X and Y coordinates to the bottom labware of the stack. I was just surprised there wasn’t an option to select the top labware and teach with the head as well, thought I’ve might missed something.

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2026-01-14T14:51:04.099Z*

Hi [@MSMDG](/u/msmdg) ,

They are currently only available in EMEA and not currently sold in the US.

Due to the height of the labware and very low reach required to shuffle Skyframes around, we recommend using CORE Grips to do the transports. Skyframes are not considered consumable and must be kept after use so the empty FTR can be replaced with a new one. Because of this, it requires moving the top labware to an open location and to shuffle the lower layer up which puts the iSWAP in a hard-to-reach location. iSWAP also has a limited grip height as gripping beyond this can lead to collision between the labware and the arm as it rotates. If the remaining labware extends below the Z height of 245 (safe travel height), you will get that error. This is to prevent the iSWAP from crashing against other labware when moving from point A to B.

There is a library called the Advanced Tip Management Library (ATML) that was developed to automate this combination of tip counting and shuffling around of the labware that I would recommend using if you plan are utilizing Skyframes. This will ensure the proper sequence is used for the topmost labware during tip pickup.

For stacked labware teaching, all the coordinates are based off the base labware and then the Z is altered by the stack height parameter in the rack definition for each consecutive stacked labware. This being said, Skyframes are considered tip modules and we do not recommend teaching/altering tip labware teaching. If you are experiencing pickup issues, this could be a sign that there is an alignment issue with the channels/MPH that requires attention.

---

## [Reply #5] MSMDG (@MSMDG)
*Posted: 2026-01-15T06:20:22.244Z*

Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) ,

Thank you for the useful information. I will keep this in mind and reach out if I have any further questions.

---
