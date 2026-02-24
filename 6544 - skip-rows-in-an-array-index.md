# Skip rows in an array Index

- **Topic URL:** https://labautomation.io/t/skip-rows-in-an-array-index/6544
- **Topic ID:** 6544
- **Total Posts:** 2

---

## [Question #1] Ann Kristin Lund  (@Annki)
*Posted: 2025-09-09T08:10:40.512Z*

Hi you all, I have a method where different volume values are pipetted based on an input file. I’m using an array index. In that input file, some rows contain the value 0, and I want the method to skip those rows when pipetting the volumes specified in the file. As it is now, the method pipettes 0 µL from the source. Does anyone have a good suggestion for how I can solve this?

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-09-09T14:22:46.611Z*

Hi [@Annki](/u/annki) ,

Using the [ChannelPatterns](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%2520Libraries%252FChannelPatterns%2520231116.pkg&mode=grid&download=1) library there is a function that will return a channel pattern as well as an array of the current volumes to transfer with that channel pattern. The channel pattern will mark each channel where a volume is set to 0 to off.

**Example array of volumes:**  

[![image](images/6544_001_315b40bd60d25ea96382db6067fe540e09e05d06.png)

image351×411 33.1 KB](images/6544_001_315b40bd60d25ea96382db6067fe540e09e05d06.png "image")

**Example logic:**  

[![image](images/6544_002_53ef5b9f877ffb75907d6a64d60c5f8573268217.png)

image1143×559 55.2 KB](images/6544_002_53ef5b9f877ffb75907d6a64d60c5f8573268217.png "image")

**Pipetting settings:**  

[![image](images/6544_003_b2ecec3524e0b90a24ac624bbf445ca6c41b0a94.png)

image837×600 35.6 KB](images/6544_003_b2ecec3524e0b90a24ac624bbf445ca6c41b0a94.png "image")

If you want to make sure the wells that have 0 volume are skipped, set the channel use to be *Channel pattern* mode.

```
2025-09-09 10:21:25.998 Microlab STAR : Initialize (Single Step) - start;
2025-09-09 10:21:26.040 Microlab STAR : Initialize (Single Step) - complete;  > channel 1: Waste,  > channel 2: Waste,  > channel 3: Waste,  > channel 4: Waste,  > channel 5: Waste,  > channel 6: Waste,  > channel 7: Waste,  > channel 8: Waste, 
2025-09-09 10:21:26.052 TRACELEVEL : Trace_04 - complete;      Channel Pattern:  "11010110"
2025-09-09 10:21:26.053 TRACELEVEL : TraceArrayHorizontally - complete; Transfer Volumes [1]: 10, [2]: 10, [3]: 0, [4]: 10, [5]: 0, [6]: 10, [7]: 10, [8]: 0
2025-09-09 10:21:26.063 Microlab STAR : 1000ul Channel Tip Pick Up (Single Step) - start;
2025-09-09 10:21:26.416 Microlab STAR : 1000ul Channel Tip Pick Up (Single Step) - complete;  > channel 1: TIP_50ulF_L_0001, 1 > channel 2: TIP_50ulF_L_0001, 2 > channel 3: TIP_50ulF_L_0001, 3 > channel 4: TIP_50ulF_L_0001, 4 > channel 5: TIP_50ulF_L_0001, 5 > channel 6: TIP_50ulF_L_0001, 6 > channel 7: TIP_50ulF_L_0001, 7 > channel 8: TIP_50ulF_L_0001, 8
2025-09-09 10:21:26.434 Microlab STAR : 1000ul Channel Aspirate (Single Step) - start;
2025-09-09 10:21:26.588 Microlab STAR : 1000ul Channel Aspirate (Single Step) - complete;  > channel 1: rgt_cont_60ml_BC_A00_0005, 1, 10 uL > channel 2: rgt_cont_60ml_BC_A00_0005, 2, 10 uL > channel 4: rgt_cont_60ml_BC_A00_0005, 4, 10 uL > channel 6: rgt_cont_60ml_BC_A00_0005, 6, 10 uL > channel 7: rgt_cont_60ml_BC_A00_0005, 7, 10 uL
2025-09-09 10:21:26.606 Microlab STAR : 1000ul Channel Dispense (Single Step) - start;
2025-09-09 10:21:26.700 Microlab STAR : 1000ul Channel Dispense (Single Step) - complete;  > channel 1: PCR_96_0001, A1, 10 uL > channel 2: PCR_96_0001, B1, 10 uL > channel 4: PCR_96_0001, D1, 10 uL > channel 6: PCR_96_0001, F1, 10 uL > channel 7: PCR_96_0001, G1, 10 uL
2025-09-09 10:21:26.705 Microlab STAR : 1000ul Channel Tip Eject (Single Step) - start;
2025-09-09 10:21:26.751 Microlab STAR : 1000ul Channel Tip Eject (Single Step) - complete;  > channel 1: Waste,  > channel 2: Waste,  > channel 3: Waste,  > channel 4: Waste,  > channel 5: Waste,  > channel 6: Waste,  > channel 7: Waste,  > channel 8: Waste, 
2025-09-09 10:21:26.753 TRACELEVEL : Trace_04 - complete;      Channel Pattern:  "01000000"
2025-09-09 10:21:26.755 TRACELEVEL : TraceArrayHorizontally - complete; Transfer Volumes [1]: 0, [2]: 10, [3]: 0, [4]: 0, [5]: 0, [6]: 0, [7]: 0, [8]: 0
2025-09-09 10:21:26.763 Microlab STAR : 1000ul Channel Tip Pick Up (Single Step) - start;
2025-09-09 10:21:26.864 Microlab STAR : 1000ul Channel Tip Pick Up (Single Step) - complete;  > channel 1: TIP_50ulF_L_0001, 9 > channel 2: TIP_50ulF_L_0001, 10 > channel 3: TIP_50ulF_L_0001, 11
2025-09-09 10:21:26.878 Microlab STAR : 1000ul Channel Aspirate (Single Step) - start;
2025-09-09 10:21:26.911 Microlab STAR : 1000ul Channel Aspirate (Single Step) - complete;  > channel 2: rgt_cont_60ml_BC_A00_0005, 2, 10 uL
2025-09-09 10:21:26.925 Microlab STAR : 1000ul Channel Dispense (Single Step) - start;
2025-09-09 10:21:26.944 Microlab STAR : 1000ul Channel Dispense (Single Step) - complete;  > channel 2: PCR_96_0001, B2, 10 uL
2025-09-09 10:21:26.949 Microlab STAR : 1000ul Channel Tip Eject (Single Step) - start;
2025-09-09 10:21:26.971 Microlab STAR : 1000ul Channel Tip Eject (Single Step) - complete;  > channel 1: Waste,  > channel 2: Waste,  > channel 3: Waste,  > channel 4: Waste,  > channel 5: Waste,  > channel 6: Waste,  > channel 7: Waste,  > channel 8: Waste,
```

---
