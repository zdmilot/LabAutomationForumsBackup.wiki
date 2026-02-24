# Finding the liquid height after aspiration and passing it on

- **Topic URL:** https://labautomation.io/t/finding-the-liquid-height-after-aspiration-and-passing-it-on/6623
- **Topic ID:** 6623
- **Total Posts:** 6

---

## [Question #1] Jeff Bishop (@j_bishop)
*Posted: 2025-09-24T23:18:37.089Z*

I’m trying to find the height of my liquid after aspiration and pass that on as the dispense height in the next step. I’m trying to pull water from a reservoir for a multi-dispense into a 384 well plate. After aspiration, I do a dispense of the first aliquot back into the reservoir as suggested in the Liquid Handling Reference Guide. An issue that IU have been running into is that this dispense, if done into air above the liquid, usually results in a droplet of liquid remaining on the outside of the tip, which is left in the first well that it dispenses to. I think that if the dispense takes place at water level, it will not retain this droplet. I’m using 50uL tips from the 1000uL channels, and dispensing 5uL per well. Jet Part Volume dispensing (the destination well is empty).

My first attempt to get it to dispense at liquid level used the Get Last Liquid level library and failed as the return from this variable was a string (of all 8 channels) rather than a floating point variable. The given error message was:

> Microlab® STAR / VANTAGE : Main - error; An error occurred while running Vector. The error description is: Floating point value expected but string received. (‘0[01,00,00,0,123.4,[02,00,00,0,123.4,[03,00,00,0,123.4,[04,00,00,0,123.4,[05,00,00,0,123.4,[06,00,00,0,123.4,[07,00,00,0,123.4,[08,00,00,0,123.4,’ found in key ‘Instrument::fluidHeight’) (0x28 - 0x2 - 0x80e)

Next I tried adding the GetLiquidLevelHeight from Star Channel Tools tweaking the recommendations in this post: [Capacitive liquid level detection (LLD) without aspiration/dispense](https://labautomation.io/t/capacitive-liquid-level-detection-lld-without-aspiration-dispense/1488)  
This returned an error that the parameter was out of range.

> Microlab® STAR / VANTAGE : Main - error; An error occurred while running Vector. The error description is: Step canceled. User-defined error handling will be used. (AX: Parameter out of range.) (0x28 - 0x1 - 0x80a)

I noticed in the trace file that the Last Liquid level returned a height of ~214.0mm while the GetLiquidLevelHeight returned a height of 31.4 (no unit given) I’ve attached a screen shot of the relevent part of the trace file and the settings from GetLiquidLevelHeight.

[![Screenshot (2)](images/6623_001_c997ad9868a89af39d55974a0ff1a29fd3cc6031_2_690x161.png)

Screenshot (2)1611×377 141 KB](images/6623_001_c997ad9868a89af39d55974a0ff1a29fd3cc6031_2_690x161.png "Screenshot (2)")

[![Screenshot (3)](images/6623_002_ea050b089c27a6d61648abbae6ff24bfe2f0138a.png)

Screenshot (3)1195×144 5.51 KB](images/6623_002_ea050b089c27a6d61648abbae6ff24bfe2f0138a.png "Screenshot (3)")

---

## [Reply #2] Pascal Houtzager (@Pascal)
*Posted: 2025-09-25T07:29:13.519Z*

Hi [@j\_bishop](/u/j_bishop)

The height returned by the GetLastLiquidLevel is the detected liquid level height (in mm) relative to deck coordinates of the instrument. Meaning that if you obtain your teaching values and substract these from that height, you receive (I presume) this 31.4mm results. I also presume your LIQUID\_LEVEL\_GetLiquidLevelHeight SMT does this by obtaining the XYZ coordinates and substracts them from these.

That doesn’t necessarily mean that this is the correct height. Check for your labware definition if that height is allowed.

---

## [Reply #3] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-09-25T14:40:53.376Z*

Hi [@j\_bishop](/u/j_bishop) ,

Your first issue you mentioned is because the return value from the *1000uL Channel Get Last Liquid Level (Single Step)* is a formatted string value. The string has to be parsed to get the individual height per channel from this return. Using the *HSLMlStarStepReturnLib::GetLastLiquidLevel* function, you can feed the return value in and specify the position (channel) that the height was measured. This value is the measured height from the deck’s perspective.

[![image](images/6623_001_8d35ea74ac1e43707621642ef39eeb57d7a39060.png)

image857×398 13.3 KB](images/6623_001_8d35ea74ac1e43707621642ef39eeb57d7a39060.png "image")

![](images/6623_002_48.png) j\_bishop:

> My first attempt to get it to dispense at liquid level used the Get Last Liquid level library and failed as the return from this variable was a string (of all 8 channels) rather than a floating point variable. The given error message was:
>
> > Microlab® STAR / VANTAGE : Main - error; An error occurred while running Vector. The error description is: Floating point value expected but string received. (‘0[01,00,00,0,123.4,[02,00,00,0,123.4,[03,00,00,0,123.4,[04,00,00,0,123.4,[05,00,00,0,123.4,[06,00,00,0,123.4,[07,00,00,0,123.4,[08,00,00,0,123.4,’ found in key ‘Instrument::fluidHeight’) (0x28 - 0x2 - 0x80e)

The *STAR Channel Tools::LIQUID\_LEVEL\_GetLiquidLevelHeight* function automates this parsing and also removes the Z Bottom from the parsed height to give you height from the bottom of the well. For the context of your trace, the liquid level from the bottom of the trough was found to be 31.4. This value could be used in your *Fix height from bottom* parameter for your dispense. I would recommend setting the *Retract distance for transport air* and *Liquid following during dispense and mix* parameters to 0 and Off respectively.

For your second issue, the error is happening on the dispense. I suspect a parameter was set that either pushed another parameter out of range or was out of range to begin with. I would need to see your dispense step and each of the parameters that were used to determine this issue.

![](images/6623_003_48.png) j\_bishop:

> This returned an error that the parameter was out of range.
>
> > Microlab® STAR / VANTAGE : Main - error; An error occurred while running Vector. The error description is: Step canceled. User-defined error handling will be used. (AX: Parameter out of range.) (0x28 - 0x1 - 0x80a)

Below is an example of getting the liquid level height and dispensing back at that height:

[![image](images/6623_004_4638a03da725e4b2d43bcdee3115175ddbac6dcc_2_690x207.png)

image1596×481 72 KB](images/6623_004_4638a03da725e4b2d43bcdee3115175ddbac6dcc_2_690x207.png "image")

---

## [Reply #4] Jeff Bishop (@j_bishop)
*Posted: 2025-09-25T16:43:26.711Z*

Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton),

Thanks for the reply.

I changed the retract distance to zero as expected, the Liquid following was already off. I reran with these setting and failed again.

I then swapped out the *STAR Channel Tools::LIQUID\_LEVEL\_GetLiquidLevelHeight* for *HSLMlStarStepReturnLib::GetLastLiquidLevel* and reran it to the same error. I’ve included screeen shots of how I set up *HSLMlStarStepReturnLib::GetLastLiquidLevel* and the dispense settings.

[![Screenshot (5)](images/6623_001_b6234f95cb815e7ba351b3d52621e6b5c0369661.png)

Screenshot (5)1014×392 12.3 KB](images/6623_001_b6234f95cb815e7ba351b3d52621e6b5c0369661.png "Screenshot (5)")

[![Screenshot (4)](images/6623_002_60e108c9f3c7965ddbfd75923a21395481a8063a_2_690x370.png)

Screenshot (4)1778×955 102 KB](images/6623_002_60e108c9f3c7965ddbfd75923a21395481a8063a_2_690x370.png "Screenshot (4)")

---

## [Reply #5] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-09-25T19:08:49.571Z*

Hi [@j\_bishop](/u/j_bishop) ,

I found your issue. The issue is the 20 value in the *Dispense position above touch*.

[![image](images/6623_001_0bbc26b6006ec5dad619c7aa4d3fc6958ffb5a3e.png)

image529×463 12 KB](images/6623_001_0bbc26b6006ec5dad619c7aa4d3fc6958ffb5a3e.png "image")

The limit for this parameter is 10 which is why it is throwing a parameter out of range error. Change *Touch off* from off to on, adjust the parameter to 5, then switch touch off back to off and close the window using OK to save this change for the command.

Even though this setting is not used, the value is still sent to the firmware for the dispense step which is why you were getting the error with all dispense height values that you calculated.

---

## [Reply #6] Jeff Bishop (@j_bishop)
*Posted: 2025-09-25T19:28:08.736Z*

Thanks [@BrandonBare\_Hamilton](/u/brandonbare_hamilton),

I just made the changes and that worked.

---
