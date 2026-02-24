# Error Message using CHAN_ACCESS_Sort1Sequence

- **Topic URL:** https://labautomation.io/t/error-message-using-chan-access-sort1sequence/6681
- **Topic ID:** 6681
- **Total Posts:** 2

---

## [Question #1] Amanda Emree (@Madclem1)
*Posted: 2025-10-06T19:25:09.802Z*

I have generated a single sequence that I am trying to sort. I have never used the Star Channel Tools library before. I am getting an error that can be seen at the bottom of the Trace snippet below. I am assuming that it is one of my settings in the command that is causing the error or perhaps my channel variable which is set to “11111111”.

The sequence Trace is fine and the index is reset before running this.

[![image](images/6681_001_52f9843d80e9d5fd9c8f0b15413e2920cd5ebf42.png)

image974×491 26.3 KB](images/6681_001_52f9843d80e9d5fd9c8f0b15413e2920cd5ebf42.png "image")

025-10-06 15:07:24.612 USER : Trace - complete; CHAN\_ACCESS\_Sort1Sequence - START

2025-10-06 15:07:24.612 USER : Trace - complete;

2025-10-06 15:07:24.639 Microlab® STARlet : Firmware Command (Single Step) - start;

2025-10-06 15:07:24.651 Microlab® STARlet : Firmware Command (Single Step) - complete; > RU: er00/00ru01000 12250 01400 13375

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-10-06T21:33:28.516Z*

Hi [@Madclem1](/u/madclem1) ,

If you can include an extra snippet of the trace or upload the file that would help deduce what you are seeing. The firmware commands that you have posted are not errors, as STAR Tools will query a few things the first time it is used. In this case, it is Querying the X arm’s min and max ranges so that the sequence knows the positions that cannot be reached by the channels in X.

This library is different from other sorting libraries as it does not sort the full sequence up front but rather gets the next N positions that are within the reach of the channels. So, the result from what you have shown should have had 8 sequence positions in ML\_STAR.DestAll as it writes to that sequence. The outputs are typically local sequences instead of deck sequences as they get overwritten with each loop. The channel pattern is also an output and not an input parameter.

See below an example of using the function for a pipetting step:  

[![image](images/6681_001_509fb9eae00a86c6e80c539dbf4b6a4dc44d856f_2_690x350.png)

image1305×663 90.3 KB](images/6681_001_509fb9eae00a86c6e80c539dbf4b6a4dc44d856f_2_690x350.png "image")

The channel pattern is used to feed the tip pick up, aspiration, and dispense and the output sequence is used in the aspirate. The positions that were used (moved to the output sequence) are then removed from the input sequence, so looping over that sequence will work just fine as that sequence will continue to shrink until all positions are used.

---
