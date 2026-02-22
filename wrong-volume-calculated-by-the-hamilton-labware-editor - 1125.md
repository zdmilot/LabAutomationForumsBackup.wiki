# Wrong volume calculated by the Hamilton Labware Editor

- **Topic URL:** https://labautomation.io/t/wrong-volume-calculated-by-the-hamilton-labware-editor/1125
- **Topic ID:** 1125
- **Total Posts:** 14

---

## [Question #1] Ivan (@ivmikh)
*Posted: 2023-02-24T00:47:40.810Z*

Volume of a round bottom segment is calculated incorrectly. The formula for the volume is correct. I wonder why the volume is incorrect and what formula is used by Venus to follow a liquid level during aspiration.  
Below is an example of a container consisting of a single rounded base segment of a 60mm diameter and of a 30mm height.  
The labware editor provides the correct formula, but a wrong volume: 42.4ml instead of 56.5ml:  

[![image](images/1125_001_6691821e654b1f462c1f5790feb68b34affc806e_2_560x500.png)

image817×729 31 KB](images/1125_001_6691821e654b1f462c1f5790feb68b34affc806e_2_560x500.png "image")

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-02-24T16:21:51.263Z*

[@ivmikh](/u/ivmikh) - Discussion related to this topic, and other helpful context can be found in [this forum post.](https://forums.pylabrobot.org/t/hslmlstar-measurecontainervolume2/273) I am not completely sure as to exactly why the reported volume for a rounded base segment is being underestimated by the labware editor application (compared to the theoretical volume based on face-value geometry), but this volume calculation (from labware editor) is not what VENUS uses at runtime to calculate liquid following, when that is toggled on.

Rather, VENUS does a separate calculation for liquid following distance based off of the starting height of the aspiration and the mixture of container segment geometries the requested volume.

More accurate techniques for using channels to measure and estimate remaining volumes in containers is discussed in the linked thread.

-Nick

---

## [Reply #3] Ivan (@ivmikh)
*Posted: 2023-03-01T20:07:38.169Z*

It is a pity that Venus doesn’t follow this formula, because the formula in the Labware Editor is correct. Moreover, for a segment with such a large diameter, a meniscus correction is negligible.

I appreciate you have provided a link to a relevant thread. However, the problem persists in this current thread:  
Why does the Hamilton Labware Editor report an incorrect volume having got a correct formula for Volume(height)?

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-03-02T14:34:34.938Z*

[@ivmikh](/u/ivmikh) - There are proprietary considerations regarding channel and MPH liquid following speed when aspirating/dispensing in complex container segment geometries. I am unaware of any container type or liquid transfer that has proven to be in incompatible with slight deviations in tip submerge depth during portions of liquid following. Please let me know if you are experiencing issues, and we can take measures for support from there.

Regarding the incorrect estimate of volume reported by the labware editor for rounded base container segments, this has been reported to our software team. What I can say is this volume estimate is not used by VENUS outside of the labware editor window you have pointed out. It’s role is mainly to give the user feedback on their container definition, during the definition process.

-Nick

---

## [Reply #5] colin wehrhan (@cwehrhan)
*Posted: 2025-11-06T23:51:09.168Z*

The linked forum post is no longer aviaible?

Question how does the Hamilton even internalize segment speeds if it is never passed to the instrument in the firmware command? Are segments even real? ZR parameter of the C0DS firmware command never seems to be sent from my testing with many segments. I do not know if I can post a screen shot of the firmware manual.

After our testing segment acceleration is backwards. **Where larger segments the pipette speeds up pipetting and smaller segments the pipette is slowing down**. For larger containers this causes us to loose tracking, not aspirating the full amount.

It feels like something with segments is either very wrong, or they are not used. This is kind of a big deal as how can you build a correct labware if the volume calculation in labware editor is not representative of what the instrument is calculating?

---

## [Reply #6] Stefan Golas (@Stefan)
*Posted: 2025-11-07T00:00:49.289Z*

Here’s the corrected link, links from before 2024 seem to be broken due to the URL change

![](images/1125_001_1250_2.png)
[HSLMLSTAR::MeasureContainerVolume2](https://labautomation.io/t/hslmlstar-measurecontainervolume2/273) [Hamilton (Venus)](/c/hamilton-venus/7)

> Does anyone else have issue when trying to use this function? It seemed like a great tool to use when trying to validate labware, but I only seem to get negative volumes or really really small volumes when using it that are definitely way off a known volume I’ve placed in a known labware container
> I use dry 300uL unfiltered tips when using the function btw.

---

## [Reply #7] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-11-07T01:29:52.232Z*

Some further clarification in the post linked below. Let us know what geometry of container you have defined so we can best assist!

![](images/1125_001_1720_2.png)
[Hamilton STAR with FluidMotion (new version). Any feedback?](https://labautomation.io/t/hamilton-star-with-fluidmotion-new-version-any-feedback/6519/8)

> I checked with the internal teams who relayed that the legacy channels have limited processing power while the X1 channels have improved components and can provide variable speeds during pipetting to better accommodate multi-segmented containers.
> The legacy channels have a fixed speed. If the liquid to be transferred is in two segments of the container, then an average speed is calculated that suits for both segments. This is sufficient for many use cases, but is now further optimized with the …

---

## [Reply #8] colin wehrhan (@cwehrhan)
*Posted: 2025-11-07T01:47:38.924Z*

Super interesting! I don’t see this noted in the programmers manual or star manual. It would probably be a good heads up!

I had always assumed the reason for making more segments was to improve liquid following accuracy. We have some square wells with significant taper which started off this whole exploration. The only way to make a tapered square well is by adding segments, which then didn’t translate to liquid following speed.

We found the more segments the less accurate liquid following became!

---

## [Reply #9] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-11-07T01:52:25.692Z*

Agreed, and let me provide some further detail:

Case 1  
The liquid is only in the conical part (segment 2) of the tube. Only the geometry of segment two (the conical shape) will be taken into account for the calculation of the liquid following speed. The speed is calculated from the height of the amount of liquid that will be removed.

[![image](images/1125_001_12ff809b7dd89517f56e0ef2a16b7718b77638d4.png)

image335×214 12.4 KB](images/1125_001_12ff809b7dd89517f56e0ef2a16b7718b77638d4.png "image")

Case 2  
The liquid is in both segments of the tube. The calculation of the liquid following speed is a mixture of the amount of liquid in segment one and the amount of liquid in segment 2. An average speed is calculated that suits both segments. The result is a slightly deeper submerge depth in the cylindrical part.

[![image](images/1125_002_fb904dc6b50cbc5a84ce6db65c8ca484b19a1f2f.png)

image302×198 12.5 KB](images/1125_002_fb904dc6b50cbc5a84ce6db65c8ca484b19a1f2f.png "image")

[![image](images/1125_003_44b45777db575c955f469696a6e9fc526cecd90f.png)

image328×238 12.6 KB](images/1125_003_44b45777db575c955f469696a6e9fc526cecd90f.png "image")

Case 3  
If Liquid Level Detection is not used, the liquid following speed will be calculated from the given fixed height above the well bottom where the aspiration should start with the known geometry of the tube. The system can calculate if this is a Case A or B:

[![image](images/1125_004_d15eb2b314a7bdf2907f7d508bb3ae5742ec62db.png)

image226×213 3.6 KB](images/1125_004_d15eb2b314a7bdf2907f7d508bb3ae5742ec62db.png "image")

---

## [Reply #10] colin wehrhan (@cwehrhan)
*Posted: 2025-11-07T02:05:44.349Z*

This is huge, we’ve been stumped with our results. This clears up a ton of our questions. Thank you!

---

## [Reply #11] colin wehrhan (@cwehrhan)
*Posted: 2025-11-07T18:44:20.032Z*

Was the incorrect volume being displayed fixed in the “new” labware editor by any chance?

---

## [Reply #12] colin wehrhan (@cwehrhan)
*Posted: 2025-11-07T18:55:29.681Z*

Not fixed  

[![image (45)](images/1125_001_69a8d44be0faebdaddadf76ae4dbb04d0ea5b271_2_689x394.png)

image (45)1268×725 23.2 KB](images/1125_001_69a8d44be0faebdaddadf76ae4dbb04d0ea5b271_2_689x394.png "image (45)")

---

## [Reply #13] colin wehrhan (@cwehrhan)
*Posted: 2025-12-18T22:32:47.160Z*

Hey Eric,

Wanted to confirm this is how the dispense tracking speed is calculated as well? Our aspiration tracking seems to be “ok” on our Eppendorf 1.5mL tubes (similar geometry to your picture), but then when they dispense at different heights they seem to lag behind quite a bit and not keep a 2mm tracking distance.

Also is there anyway to trace/access/see this internally calculated speed?

On further inspection it appears that these errors only occur in our v-cone segment of labware. Would really like to check the tracking speed, or if there are known issues with tracking in v-cones?

---

## [Reply #14] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-12-19T14:48:19.160Z*

Hi [@cwehrhan](/u/cwehrhan) ,

Does your tube definition have 2 or 3 segments? The liquid following is calculated based off the first 2 segments it encounters. For aspiration, that could potentially be from the top segment to the second segment (for Eppendorf 1.5mL this is typically the cylinder into the v-cone). For dispense, this interaction is in reverse (bottom to top). I’m wondering if you have the round bottom segment still in the definition which is skewing the calculation leading to the slower following (smaller travel distance). Our recommendation would be to have a max of 2 segments for containers.

There isn’t a way to trace out this calculation, but the com trace file will have it in the parameter (fp param per channel). Aspirate commands are C0AS and dispense commands are C0DS, so if you search for those commands and compare your pipetting time from the trace file you can see what the fp value is being used for the transfer.

A note on this: fp is the travel distance, not the speed. The timing of the transfer is calculated from the volume/flow rate.

Something you can do to subtly tweak the liquid following without changing the container file is to use the **Tip Tracking Speed (Single Step)** command (you usually have to unhide this command in the system configuration editor). This factor affects how the fp parameter is calculated. Factor of 0.5 would half the value and a factor of 2.0 would double the value resulting in the tracking either slowing or speeding up with a factor of 1.0 using the default calculation. For the dispense, you can set the factor to 1.5 or 1.75 and see if this is enough dial in the liquid following for only the dispense. Just make sure to set it back to 1.0 after the command.

[![image](images/1125_001_1c0101bbc9f2c44934c32ff7c69c6b206c1d28b0.png)

image260×204 4.22 KB](images/1125_001_1c0101bbc9f2c44934c32ff7c69c6b206c1d28b0.png "image")

---
