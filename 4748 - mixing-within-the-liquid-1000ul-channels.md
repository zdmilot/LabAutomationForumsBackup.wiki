# Mixing within the Liquid 1000uL Channels

- **Topic URL:** https://labautomation.io/t/mixing-within-the-liquid-1000ul-channels/4748
- **Topic ID:** 4748
- **Total Posts:** 15

---

## [Question #1] S (@Ham)
*Posted: 2024-10-21T16:55:35.005Z*

Hello!

I am trying to complete a mixing step without the single channels raising up above the well and back down again between mix cycles as they currently do. Below are the settings for this step. According to my searches in the forum when trying to see if this had been resolved before, I saw that this can get tricky with fixed height dispenses because the mix height is ignored (?), so I am not sure what the best way forward is. Thank you!

[![image](images/4748_001_a71f76a955a7ebdb3fd94de90bc638e7ee79e5ab.png)

image883×501 21.5 KB](images/4748_001_a71f76a955a7ebdb3fd94de90bc638e7ee79e5ab.png "image")

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-10-21T17:16:49.015Z*

Hi [@Ham](/u/ham) ,

You have to use the functions from STAR Tools :: Pipetting Tools to control the end height of the pipetting step. You can download the demo [here.](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FSTAR%20Tools%20Demo%20240507.pkg&mode=grid&download=1)

[![image](images/4748_001_59bc20cf660c18c2596f90588eeb49f2a9249415_2_690x369.png)

image1192×638 59.8 KB](images/4748_001_59bc20cf660c18c2596f90588eeb49f2a9249415_2_690x369.png "image")

---

## [Reply #3] colin wehrhan (@cwehrhan)
*Posted: 2024-10-21T23:04:01.013Z*

Hi Brandon,

Is there a copy of star tools that is not a .pkg?

Thanks,  
Colin

---

## [Reply #4] Pascal Houtzager (@Pascal)
*Posted: 2024-10-22T11:09:06.764Z*

Hi [@cwehrhan](/u/cwehrhan)

What I do here, in Venus. I do not import as recovery but as user specified and I create a “dump” directory on my desktop. That way I can import what I want where I want ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #5] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-10-22T13:40:38.640Z*

Hi [@cwehrhan](/u/cwehrhan) ,

STAR Tools is a collection of several libraries and functions. A pkg combines these files into one easy to share file so that they can be imported within VENUS to prevent file loss. My recommendation is to always import a pkg using Recovery mode and when prompted to overwrite a file to select **No to All.**

Once imported, STAR Tools will be located at **C:\Program Files (x86)\HAMILTON\Library\STAR Tools** and will include a demo method and 5 SMT libraries.

---

## [Reply #6] colin wehrhan (@cwehrhan)
*Posted: 2024-10-22T16:55:30.052Z*

Hi Brandon,

Gotcha, thought it was a normal HSL library, not a collection of .smt’s + HSL! Imported without overwriting our current libraries thanks!

---

## [Reply #7] S (@Ham)
*Posted: 2024-10-22T17:47:20.293Z*

Hi Brandon,

Thank you so much for the information and resource! How is this implemented? I have the .smt open and see the PIP\_MixFromFixedHeight submethod, but how do you implement it within the method as you show in the photo you sent?

---

## [Reply #8] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-10-22T19:06:00.034Z*

Hi [@Ham](/u/ham) ,

Like all libraries, they can be added to your method by selecting **Method** at the top of the file and then select **Libraries…**. From there you can select **Add Library…** and then browse to **C:\Program Files (x86)\HAMILTON\Library\STAR Tools\STAR Pipetting Tools**.

![image](images/4748_001_76783adc475b0ddd1796801caa8633e3f8638263.png)

[![image](images/4748_002_9ca172d7a46977b61ce53f7e51dd067c9f5b553d.png)

image973×463 38.6 KB](images/4748_002_9ca172d7a46977b61ce53f7e51dd067c9f5b553d.png "image")

The aspirate, dispense, and Mix functions all function similar to each other. It is sequence based but requires all positions to be within the same X coordinate at the time of pipetting.

You give each function an array of heights. These are in reference to the bottom of the well. You can use the **TOOL\_BuildArrayForChannels** function to build these arrays.

[![image](images/4748_003_b4f19199a94f1509c2a73ac6687f533e47227871.png)

image828×345 10.3 KB](images/4748_003_b4f19199a94f1509c2a73ac6687f533e47227871.png "image")

From there, you reference the sequence, channel pattern, and end position you want the channels to go to after performing the task.

[![image](images/4748_004_ee93e131207d78e18ef646bc8d43a8b48cfce741.png)

image1145×456 26.1 KB](images/4748_004_ee93e131207d78e18ef646bc8d43a8b48cfce741.png "image")

| End Position | Location of Channels at End of Command |
| --- | --- |
| 0 | Moves the channels to travel height which is Z coordinate 245 |
| 1 | Moves the channels to Labware Clearance which is dictated by the labware definition |
| 2 | Moves the channels to the entrance of the well which is dictated by the labware definition |
| 3 | Keeps the channels at the same location that the pipetting step occurred |

You do need to pick up tips and eject tips before and after the commands.

**NOTE:** Sample tracking is not accounted for with these commands!

---

## [Reply #9] S (@Ham)
*Posted: 2024-10-23T13:04:16.027Z*

Thank you so much for the detailed explanation!

I have a quick clarifying question:

For the channel pattern str, what is the string defined as? I have values for everything else ready, but am not sure what this variable is suppoed to be beyond relating to the location of the mix.

---

## [Reply #10] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-10-23T13:48:41.912Z*

Hi [@Ham](/u/ham) ,

The channel pattern is a string variable that dictates which channel is being used where 1 = channel active and 0 = channel not active. The pattern is in order from left to right corresponding to channels 1 through N in that order. So, a channel pattern of “11110000” means only channels 1-4 are active for that function.

You can use the function **PIP\_BuildChannelPatternFromSequence** to build your channel pattern so that it is compliant with the Pipetting Tools functions.

[![image](images/4748_001_7447e800b00bf3de37aa84b37d46bd9e3bd544ac.png)

image1145×456 12.5 KB](images/4748_001_7447e800b00bf3de37aa84b37d46bd9e3bd544ac.png "image")

**NOTE:** It is advised that the same channel pattern that is used for pipetting is used for the Tip Pick up as well to ensure the correct channels have tips loaded.

---

## [Reply #11] S (@Ham)
*Posted: 2024-10-23T14:38:42.202Z*

Great, thank you! I really appreciate all of the help, I look forward to testing this out soon.

It appears there is a syntax error in my input. This mix is happening within a submethod with the i\_plateLocationSeq variable passed through it. Using the general aspirate/dispense steps with this sequence works fine and is defined as ML\_STAR.sequencename. It appears that the issue is within the BuildChannelPatternFromSequence step. Also, I see VANTAGE within the error messages - are those unrelated files that are in use when this is used on a Vantage? I would be implementing this on a Star.

[![image](images/4748_001_29011e253113f3cf7e04a1600bc04fadd38227fc.png)

image1213×369 13.3 KB](images/4748_001_29011e253113f3cf7e04a1600bc04fadd38227fc.png "image")

[![image](images/4748_002_850485881c51223162258aa4ac0a23b9cbb44d3d.png)

image1381×529 14.6 KB](images/4748_002_850485881c51223162258aa4ac0a23b9cbb44d3d.png "image")

[![image](images/4748_003_68459fe91426bc99290f516e50c7d21f458b555a.png)

image1376×531 27.5 KB](images/4748_003_68459fe91426bc99290f516e50c7d21f458b555a.png "image")

---

## [Reply #12] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-10-23T14:59:38.908Z*

Hi [@Ham](/u/ham) ,

It looks like you had an older version of the library installed prior to importing. To fix, delete the folder **C:\Program Files (x86)\HAMILTON\Library\STAR Tools** then reimport the demo pkg using recovery mode and selecting no to all. That should fix the first set of errors. Make sure to have your method closed before importing.

The liquid class library needs to be installed for the second set. You can download it from the link below:

[Liquid Class Library V1.1.1](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FLiquid%20Class%20Library%2FInstall%20LiquidClassLibrary%20V1.1.1.exe&mode=grid&download=1)

When installing, do not check the box for WhipPip liquid classes when prompted.

---

## [Reply #13] S (@Ham)
*Posted: 2024-10-23T17:59:22.151Z*

Thank you! That would explain this error when trying to import into Venus 4  
![NewVersionError](images/4748_001_becdea87e6b1c69266737c89059337c1ff78fe32.png)

---

## [Reply #14] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-10-23T18:00:31.729Z*

[@Ham](/u/ham) ,

Yeah, in this instance you can disregard that warning. The library was written in a way to be compliant still with VENUS 4.

---

## [Reply #15] VantageHandler (@VantageHandler)
*Posted: 2024-10-29T19:02:46.518Z*

Could you use this same library to mix in a variety of locations within the same well without returning to transport height? … I’m working on a similar mixing dilemma - currently, I’ve defined 6 mixing locations per well of a 24-well plate (a hexagon), and I am currently accessing each position for mixing with a virtual labware shift for each location. Ideally, the channels would be able to stay at mixing height when moving between each of these locations within the same well. Any thoughts?

Also to confirm, star tools should work just the same on vantage?

---
