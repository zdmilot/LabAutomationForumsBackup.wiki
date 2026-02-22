# Load all waste sequences properly (STAR)

- **Topic URL:** https://labautomation.io/t/load-all-waste-sequences-properly-star/1964
- **Topic ID:** 1964
- **Total Posts:** 4

---

## [Question #1] Hans-Otto (@yunghans)
*Posted: 2023-08-07T12:25:52.427Z*

Hey all!

I simply tried to export and import a method from one robot to another and was able to do so (after solving some small issues).

There is still one thing I can’s get done:  
When the robot initiates it only loads the first 8 waste positions and not all the 16 available (picture).

How can all 16 positions be loaded correctly?

I want the 8 channels to spread with some space in between them when ejecting the tips and not super close next to each other.

Thanks in advance!

[![IMG_6811](images/1964_001_cfe3adc900a9a304be23ab3aaff9d9b7670a0ac5_2_375x500.jpeg)

IMG\_68111920×2560 942 KB](images/1964_001_cfe3adc900a9a304be23ab3aaff9d9b7670a0ac5_2_375x500.jpeg "IMG_6811")

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-08-07T14:39:26.698Z*

Is this occurring in simulation? Or is this occurring in live runs?

During live runs, the channels should spread upon tip eject to waste as default, if selecting the default waste option for the tip eject step instead of a custom sequence. Simulated runs will animate the channel tip eject differently (compressed to raster) than live runs.

Let me know if this is the case. Thanks.

-Nick

---

## [Reply #3] Hans-Otto (@yunghans)
*Posted: 2023-08-07T15:06:54.896Z*

Simulation.  
I have only tried simulation yet, because I try to be very cautious in my approach, but since there is no real danger here I can have a real run tomorrow and see!  
Will definitely let you know.

---

## [Reply #4] Hans-Otto (@yunghans)
*Posted: 2023-08-08T11:34:35.577Z*

You were right!

---
