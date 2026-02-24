# 8 Channel Speed

- **Topic URL:** https://labautomation.io/t/8-channel-speed/1424
- **Topic ID:** 1424
- **Total Posts:** 6

---

## [Question #1] Max Gildemeister (@max_gildemeister)
*Posted: 2023-04-21T16:10:47.734Z*

Hi all,

Is there a firmware command or something similar for controlling the speed at which the 8 channel moves up/down? Trying to make it a bit gentler with some septum tubes I’m testing.

---

## [Reply #2] Evan (@evwolfson)
*Posted: 2023-04-21T16:16:23.294Z*

I think you’re looking for “Swap Speed” defined in the liquid editor.  
From the help menu:

> Swap speed [mm/s]  
> Speed at which the dispensing head is removed from the liquid.

[![image](images/1424_001_82cd136807905f82661304816e8ee8f3ee8d5780_2_449x500.png)

image826×918 104 KB](images/1424_001_82cd136807905f82661304816e8ee8f3ee8d5780_2_449x500.png "image")

---

## [Reply #3] Max Gildemeister (@max_gildemeister)
*Posted: 2023-04-21T16:22:15.028Z*

Thanks! I’ll try that out. But I think I’m more interested in the opposite of that (speed at which head is moved down to dispense liquid) since that’s where I’ve seen issues.

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-04-21T16:27:16.633Z*

[@max\_gildemeister](/u/max_gildemeister) - If you reach out to you local applications support, they will be able to assist with this. If you need any assistance getting pointed in the right direction, message me directly and I can help get you squared away.

-Nick

---

## [Reply #5] Kalpesh Gupta (@Kalpesh)
*Posted: 2023-04-22T02:33:31.956Z*

Are you looking for channel or Head?

---

## [Reply #6] Gil (@sgils)
*Posted: 2023-04-28T00:05:33.951Z*

Hi [@max\_gildemeister](/u/max_gildemeister),

I had a similar challenge recently and was able to do this via firmware commands. Just need to remember to set things back to default after you’re done, otherwise it will persist until your next initialization.

I should say support were reluctant to advise us to use Firmware commands, so careful running these, they have no error handling and things could break…

Specifically I used the following `Firmware Commands` for channel 1; might need to do that for each channel you want to slow down: command `"P1ZA"` parameter `"zv01000"` to slow it down, then command `"P1ZA"` parameter `"zv12000"` to set it back to default speed.

![image](images/1424_001_f37ebec5591086c24feb6f69a6a2ecdef5150305.jpeg)

---
