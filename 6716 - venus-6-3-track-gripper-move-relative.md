# Venus 6.3 Track Gripper Move Relative

- **Topic URL:** https://labautomation.io/t/venus-6-3-track-gripper-move-relative/6716
- **Topic ID:** 6716
- **Total Posts:** 3

---

## [Question #1] rich_panini (@rich_panini)
*Posted: 2025-10-14T20:16:21.018Z*

Is there a way to get TG location/coordinates as an output?

I am trying to make this new Move Relative command work for my application, but I do need to know where it currently is programmatically.

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2025-10-14T22:06:57.230Z*

Hi [@rich\_panini](/u/rich_panini) and welcome to the forum!

If you wouldn’t mind providing some context and details about your intended application that you don’t mind sharing, I can propose a path or paths forward. The TG uses a different coordinate system (axis-centric) than the typical cartesian XYZ coordinates used in VENUS for labware location, so retrieving the TG axis positions might not be immediately useful for you, depending on your intended use case.

Thanks.

-Nick

---

## [Reply #3] rich_panini (@rich_panini)
*Posted: 2025-10-14T23:25:22.556Z*

Hi Nick and thank you!

I have an in house scheduler that communicates with the VENUS at runtime. The idea is to micromanage VENUS as much as possible.  
For this case I want to get current TG location, then use the new Relative Move command to build a series of moves to drive to a custom location.

Essentially, I want to be able to build paths inside my scheduler environment (Python) and not in Path editor for more flexibility.

---
