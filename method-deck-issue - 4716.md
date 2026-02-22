# Method Deck Issue

- **Topic URL:** https://labautomation.io/t/method-deck-issue/4716
- **Topic ID:** 4716
- **Total Posts:** 5

---

## [Question #1] automation_viome (@automation_viome)
*Posted: 2024-10-15T20:53:17.463Z*

Hi All,

I am trying to create a method in Venus6 but am running into difficulties when testing on the STAR. As you can see from the deck map, I have sample carriers back-to-back with a tip carrier at the end.

[![Screenshot 2024-10-15 132645](images/4716_001_2cb0dd4265da5ab1039101857314f94b0736c87a_2_690x290.jpeg)

Screenshot 2024-10-15 1326451611×678 155 KB](images/4716_001_2cb0dd4265da5ab1039101857314f94b0736c87a_2_690x290.jpeg "Screenshot 2024-10-15 132645")

In simulation mode I saw that the carriers had no problem being loaded and unloaded. However, when testing on instrument the autoload moves to track 1 to unload the first carrier, even though it spans tracks 1-2 and the autoload rail is on track 2. I attempted to compensate by changing the X-position of the carriers to select the correct track, but Venus flags an error that the position is already occupied if I try this option (it is not occupied).

[![Screenshot 2024-10-15 133744](images/4716_002_4c7904ee65d985252456c89f1c9f1c7479a2be5d.png)

Screenshot 2024-10-15 1337441391×107 5.8 KB](images/4716_002_4c7904ee65d985252456c89f1c9f1c7479a2be5d.png "Screenshot 2024-10-15 133744")

Changes to the X-position will also have an effect on pipetting position and aspirating/dispensing.

Here are the carriers currently on the deck:  
16x - SMP\_CAR\_12\_29x115\_A00  
16x - SMP\_CAR\_32\_Starstedt\_72\_730\_406  
1x - TIP\_CAR\_480\_A00

I am wondering if this is an error with the labware or will I be required to add a 1 track gap between all carriers? This would not be optimal to maximize carrier space. It seems like the autoload is simply going to the wrong track to unload the carrier. Any help is appreciated!

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-10-15T21:52:36.626Z*

Hi [@automation\_viome](/u/automation_viome) ,

Can you confirm the 2T tube carrier is snapped on to the deck? See below for an example:

[![image](images/4716_001_806bd4fdf8cb81bfd286c0f1ca615292bef83230_2_277x500.png)

image339×610 21.4 KB](images/4716_001_806bd4fdf8cb81bfd286c0f1ca615292bef83230_2_277x500.png "image")

Can you also confirm the X location when you see it shift to the left?  
![image](images/4716_002_6bfe5af4a3b54bca5f16b92c51d2acc9ac3dbeff.png)

This issue is typically seen when the coordinate of the tube carrier is shifted too far to the left or right. Venus takes this location into consideration when determining the track. If it is shifted too far to the left, it will round down to the earlier track.

If you need to shift the location due to teaching, you need to apply it to the labware definition as opposed to the deck.

[![image](images/4716_003_30e228853cf1a0390327d9b981e45c0888c571fb_2_690x388.png)

image1280×720 37.9 KB](images/4716_003_30e228853cf1a0390327d9b981e45c0888c571fb_2_690x388.png "image")

---

## [Reply #3] automation_viome (@automation_viome)
*Posted: 2024-10-15T22:58:57.422Z*

Hi Brandon,

I can confirm that the carrier is snapped onto the deck, here is a screengrab.  

[![Screenshot 2024-10-15 152838](images/4716_001_455f3f1c3f83ca30ec9af2d1da00ec9c61a7672b_2_690x280.jpeg)

Screenshot 2024-10-15 1528381604×652 166 KB](images/4716_001_455f3f1c3f83ca30ec9af2d1da00ec9c61a7672b_2_690x280.jpeg "Screenshot 2024-10-15 152838")

Here are the current positions of the above carrier  
![Screenshot 2024-10-15 153105](images/4716_002_67c825f57bf12f01520c85adb9e2e3f6f7313124.png)

Here are the positions of the carrier I X-shifted (on a different layer) to test that the autoload could grab it. On this layer is where I got the occupied track error.  

[![Screenshot 2024-10-15 154244](images/4716_003_68b64d5339a2058ce396bf2b93849e073dd18e76_2_690x425.png)

Screenshot 2024-10-15 1542441501×925 215 KB](images/4716_003_68b64d5339a2058ce396bf2b93849e073dd18e76_2_690x425.png "Screenshot 2024-10-15 154244")

Thank you very much for your help!

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-10-16T14:09:11.068Z*

Hi [@automation\_viome](/u/automation_viome) ,

I was able to reproduce your issue. Unfortunately, it looks like you must have taught the position which rounded the X coordinate from 126.050 to 126.000. With how the track is calculated the coordinate must be right on the line between track 1 and 2 (visually you can see this on the model). So, when it was lowered, it likely rounded down to the lower track. If you change the X back to 126.050, you should see it attempt to load at track 2 like normal.

I can see that you have a higher Z than default 162.4 vs 115. If you apply your teaching to a new labware definition using the container offset values within the rck file, you can avoid this situation.

---

## [Reply #5] automation_viome (@automation_viome)
*Posted: 2024-10-16T21:10:06.177Z*

Ahh I see! I just tested the new x-values and all carriers are being loaded/unloaded properly. Thanks so much for your help!

---
