# Dispense on the fly

- **Topic URL:** https://labautomation.io/t/dispense-on-the-fly/1948
- **Topic ID:** 1948
- **Total Posts:** 12

---

## [Question #1] MichaelSylvester_LXS (@MichaelSylvester_LXS)
*Posted: 2023-08-04T12:19:37.399Z*

Hello everyone, im searching for someone with knowledge about the dispense on the fly step on a Microlab Star.

What i observed so far is:  
I got it working for a single plate even with excluded wells, but if there is more positions in the sequence than volume in the tips, the Microlab processes the sequence without error. The result is that columns will only be partly filled or empty.

Does anyone have a smart idea how i can loop the dispense on the fly over more than one plate with a new aspirate in between?

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-08-04T14:09:56.122Z*

Hi Michael,

To ensure even distribution of liquid to each target well from a parent channel during a dispense on the fly step, the key step parameter is X speed (the speed at which the channels will traverse labware during shot delivery).

The dispense rate during delivery is modulated by the liquid class, so the X speed should be configured such that X travel and plunger/dispense movement end at the same time (at the end of the plate). If the X speed is too slow, then the dispense will be complete before reaching the end of the plate. If the X speed is too fast, the channels will reach the end of the plate too early, and the channels will over deliver the remaining volume to the final set of wells.

[![image](images/1948_001_28a930bae47d6e704e67e567be7331736436c16e.png)

image1019×304 6.16 KB](images/1948_001_28a930bae47d6e704e67e567be7331736436c16e.png "image")

An X speed of 0 (auto) will trigger VENUS to auto-calculate and apply an optimized X speed for the dispense and labware. Of course, this is ultimately a theoretical starting point and may need to be fine-tuned for different liquids and liquid classes.

Regarding using a loop to dispense to multiple plates, once your dispense parameters have been tweaked to consistent and robust performance (based on the above), I would program the same way as any other aspiration and dispense loop which use single steps. The specific logic and sequence handling used will vary per your scenario/requirements. In your case, each iteration of the loop would process a single plate.

Thanks.

-Nick

---

## [Reply #3] MichaelSylvester_LXS (@MichaelSylvester_LXS)
*Posted: 2023-08-04T14:33:13.955Z*

Hey Nick,  
thank for your reply. Setting up the dispense to fit on one plate wasn’t that hard and is already workingexcept when you have more liquid to dispense than a tip can hold.  
For example:  
We use a 12 Channel Head (in this specific case with 1ml Tips) with Portrait plates. When dispensing 180µL to each well, the first 5 Wells will have the exact amount of 180µL. The 6th Well is left with only 100µL and the Wells 7 and 8 are empty, because the Head doesn’t stop, even though it should know that there is no more volume left and should give an error.  
Do i need to fiddle around with sequence calculating and setting new endpoints in order to stop the head and get new liquid?

For the normal dispensing loop i usually break the dispensing loop on liquid error to get new volume, or calculate beforehand how many dispenses it can do.

What are your advices?

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-08-04T15:48:39.013Z*

If it were me, I would run a calculation to determine if my total dispense volume per channel exceeds the maximum volume supported by the liquid class being used. In these cases, I would opt to perform multiple dispense on the fly commands for the same plate, in which each iteration would dispense to the entire plate at a reduced volume, where the multiple steps to the same plate would ultimately yield the target volume per well.

In your case, you are targeting 180uL per well at 8 wells per channel (1.44mL), using 1mL tips. The minimum number of iterations needed to achieve this using 1mL tips is 2. The simplest option in this case is to divide the target volume by the number of iterations, and repeat the step accordingly in a loop.

This would be easier than making a grouping of partial sequences that would comprise the plate, and takes the same amount of time.

Thanks.

-Nick

---

## [Reply #5] MichaelSylvester_LXS (@MichaelSylvester_LXS)
*Posted: 2023-08-21T08:23:58.186Z*

Hey Nick,  
that is as embarrassingly simple as it is clever. I will try it and reply the results. I will also do some time stopping to get a rough idea how this will affect my runs.

Thank you!

---

## [Reply #6] Wictor  (@WictorGummesson)
*Posted: 2024-10-10T15:20:31.307Z*

Hi,

I have an issue where I cannot go directly to aspirate new liquid after I filled on 96-well plate (I want to do 5 of them), Venus states that Blowout isn’t allowed with the jet dispense setting.  
My fix was to discard tips after every “dispense on the fly” and pickup new ones at the start of each plate. This is of course wasteful and time consuming.

How do I loop my protocol so that i do not have to only have an initial tip pick up then keep the same tips throughout the full sequence/5 plates. I am dispensing all the liquid that i aspirate for every loop.

Thanks for the help sofar!

---

## [Reply #8] Ben (@bp11)
*Posted: 2024-10-10T16:12:20.754Z*

Hi Wictor,

If you aren’t already, I suggest using the single-step tip pickup, aspirate and dispense to complete the actions of your loop:

![image](images/1948_001_7fc1221b5fb21f6abff4c1e3755185e65ac38fb7.png)

The issue you describe sounds like it is specific to your liquid class. You can set your blowout volume to 0 if you still want to use Jet Dispense. Otherwise, you can could use “Surface Empty Tip” if the blowout is required to get the correct volume. What type of liquid/ solution are you pipetting?

---

## [Reply #9] Wictor  (@WictorGummesson)
*Posted: 2024-10-10T17:03:05.605Z*

Hi,

I am using the single step as above and I am just pipetting water for this protocol. Will try blowout volume = 0 and try the “Surface Empty Tip”. Yes i think since I aspirate only the exact volume needed I might be better of with the SEP…

Will test it out tomorrow and see if it leads anywhere ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")  
Thanks for the suggestions!

---

## [Reply #10] Wictor  (@WictorGummesson)
*Posted: 2024-10-11T07:00:28.939Z*

Hi,

I found the issue, not related to LC, but just me missing the option to aspirate continuously (in the aspirate single step settings) . Check that box and the system will be able to use the same tips for the whole multi-disp. Thanks!

---

## [Reply #11] zachary.milot (@zachary.milot)
*Posted: 2024-10-16T02:55:42.149Z*

Does anyone know what the precision is for the dispense on the fly? I am sure this depends on the tip type and volume dispensed but I am curious to see what the variation is/if anyone has tested how precise this method is vs multi dispense (surface vs jet).

---

## [Reply #12] Noah (@NoahK)
*Posted: 2025-05-12T18:01:48.796Z*

Hi Michael,  
I’m using the dispense on the fly mode and can’t seem to understand how to properly use the excluded wells function. I assumed it would be a sequence, but it only lets me choose variables. Any advice?

Best,  
Noah

---

## [Reply #13] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-05-12T19:43:27.772Z*

Hi [@NoahK](/u/noahk),

The “Exclude labware positions” parameter for Dispense on the Fly requires a comma-delimited string of positions to be skipped (e.g. “B2,C11,G9”). This is why only variables show in the drop-down, as said string would generally be generated then stored in a variable. The Help File opened from the Advanced window has more details:

[![image](images/1948_001_212f18bcf288060c00d226d04ab20c064d501e44.png)

image835×289 7.81 KB](images/1948_001_212f18bcf288060c00d226d04ab20c064d501e44.png "image")

Thank you,  
Dan

---
