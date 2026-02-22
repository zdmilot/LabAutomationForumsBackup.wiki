# Extracting Labware Coordinates on from the deck layout

- **Topic URL:** https://labautomation.io/t/extracting-labware-coordinates-on-from-the-deck-layout/1098
- **Topic ID:** 1098
- **Total Posts:** 2

---

## [Question #1] Starrif2263 (@Starrif2263)
*Posted: 2023-02-17T20:40:29.841Z*

Hello Forum,  
Is there away to extract all the labware coordinates on the deck layout? I found myself tweaking custom labware coordinates from instrument to instrument. It would be great if i can just print them all in a file for example for tracking purpose.  
Cheers,  
A.

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-02-17T21:41:09.255Z*

[@Starrif2263](/u/starrif2263) - Yes, this is done most commonly with the HSLDevLib library (a default library that installs with VENUS), using the ‘DevGetLabwarePosition’ function. Using the labware ID of the rack who’s deck coordinates you would like to retrieve, the function will output the deck x, y, z and angle.

[![image](images/1098_001_8046d3097ce810e9dc67e2e7a9f6c908b76967ff.png)

image832×340 14.6 KB](images/1098_001_8046d3097ce810e9dc67e2e7a9f6c908b76967ff.png "image")

There are additional functions in the library that can retrieve deck coordinates of individual positions within a rack, if desired.

-Nick

---
