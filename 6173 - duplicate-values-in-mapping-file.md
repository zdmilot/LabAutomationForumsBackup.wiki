# Duplicate values in mapping file

- **Topic URL:** https://labautomation.io/t/duplicate-values-in-mapping-file/6173
- **Topic ID:** 6173
- **Total Posts:** 3

---

## [Question #1] InnerKK (@InnerKK)
*Posted: 2025-06-11T18:38:44.483Z*

Hi All,

Back again with another mapping file question. So the protocol I have is as follows: I have a 96 well plate where each sample in that plate could be added to up to 7 master mixes in a 384 well plate. My input file contains the sample information, and which samples need which master mix. From there I have the information separated into 7 different sequences based on the master mix, which may or may not contain the same samples coming from the 96 well plate. For instance, the sample in well A1 needs master mixes 3 and 5, so both the sequences for MM3 and MM5 contain A1. The robot then loads all the master mixes first, outputs a mapping file for those transfers, and then moves to adding samples separated by master mixes. So the robot transfers all the samples needed for MM1, then cycles back to the 96 well plate to do the ones for MM2, and so on, and is supposed to output a second, separate mapping file for these transfers. The issue arises when samples are used more than once (in this test protocol twice) - the mapping file notes both transfers, but then copies the first transfer twice

[![image](images/6173_001_9fc7057687e3e451c98b934924eab7dfebe9e1ce.png)

image379×329 1.5 KB](images/6173_001_9fc7057687e3e451c98b934924eab7dfebe9e1ce.png "image")

In the simulation run, the sample transfers are not duplicated, so I know its not the robot double adding things. I’m trying to figure out if there is a setting I’m missing, or if its a bug. Any advice would be greatly appreciated, thanks!

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-06-16T17:58:49.136Z*

Hi [@InnerKK](/u/innerkk),

What you’re experiencing here is similar to the total volume that gets printed in the mapping report (see this [thread](https://labautomation.io/t/mapping-files-is-it-possible-to-display-a-volume-pipetted-rather-than-the-total-volume-in-a-target/1299)). Tracking data in the Vector Database is stored based on Labware ID, not sequence name. As such, when a mapping report is generated for a target sequence, it is actually pulling all data related to the Labware ID, not just the given sequence name. This leads to the duplicates that you’re seeing in your output file, as you are using different sequences for pipetting, but all referencing the same Labware ID and positions. Like the linked thread suggests, a way to work around this is by using the Remove Labware function between rounds of pipetting to clear the Database of the previous pipetting data. If your labware has a barcode, then you’ll also want to use a Set Labware Barcode function after the remove to reassign the corresponding barcode.

[![{4FC296F6-ED22-440F-9E29-2A4CAAE43CBB}](images/6173_001_4ceb2cd1b9c97ffc9d341370563727754e3a4391.png)

{4FC296F6-ED22-440F-9E29-2A4CAAE43CBB}371×410 6.77 KB](images/6173_001_4ceb2cd1b9c97ffc9d341370563727754e3a4391.png "{4FC296F6-ED22-440F-9E29-2A4CAAE43CBB}")

Thank you,  
Dan

---

## [Reply #3] InnerKK (@InnerKK)
*Posted: 2025-06-16T22:10:01.391Z*

Awesome, thank you so much Dan! I had a feeling it was something simple I was missing.

---
