# Aspiration volume disorder caused by channel variable

- **Topic URL:** https://labautomation.io/t/aspiration-volume-disorder-caused-by-channel-variable/6370
- **Topic ID:** 6370
- **Total Posts:** 3

---

## [Question #1] bigcrab (@bigcrab)
*Posted: 2025-08-01T07:58:37.771Z*

Hey guys,  
I want to use only the middle 4 channels due to damaged channels，so the channels are set as variables, such as “00111100”. The “channel use” is set to “all sequence position”. Now, the problem is that the 3rd channel can aspriate from A1, but the volume is that of C1. How can I make the volume start from the first element of the Volume array?

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-08-01T15:01:51.694Z*

Hi [@bigcrab](/u/bigcrab) ,

When a Volume is passed in via array to the channels, it will always associate a volume for each channel. Even if the channel is turned off in the channel pattern. You will need to update your array of volumes to compensate for this by interjecting 0 volumes in the array to skip over the channels that will not be used.

An alternative would be to set the volumes individually per channel:

[![image](images/6370_001_71dc0a1e6a795d54ae6ae4df9e0126d7778c704b_2_404x500.png)

image1323×1634 195 KB](images/6370_001_71dc0a1e6a795d54ae6ae4df9e0126d7778c704b_2_404x500.png "image")

[![image](images/6370_002_8459627a41627c4fd8b97d25af7819beb3c0153b_2_684x500.png)

image1015×741 97 KB](images/6370_002_8459627a41627c4fd8b97d25af7819beb3c0153b_2_684x500.png "image")

The above logic loops over the sequences and grabs up to the next 4 volumes and sets them to the 4 middle channels. Using a static channel pattern and looping over the sequence will automatically truncate the channel pattern if the sequence is less that 4 remaining.

```
2025-08-01 11:00:09.132 Microlab STAR : 1000ul Channel Tip Pick Up (Single Step) - start;
2025-08-01 11:00:09.379 Microlab STAR : 1000ul Channel Tip Pick Up (Single Step) - complete;  > channel 3: STF_L_0001, 1 > channel 4: STF_L_0001, 2 > channel 5: STF_L_0001, 3 > channel 6: STF_L_0001, 4
2025-08-01 11:00:09.396 Microlab STAR : 1000ul Channel Aspirate (Single Step) - start;
2025-08-01 11:00:09.585 Microlab STAR : 1000ul Channel Aspirate (Single Step) - complete;  > channel 3: Cos_96_DW_1mL_0001, A1, 50 uL > channel 4: Cos_96_DW_1mL_0001, B1, 100 uL > channel 5: Cos_96_DW_1mL_0001, C1, 150 uL > channel 6: Cos_96_DW_1mL_0001, D1, 200 uL
2025-08-01 11:00:09.602 Microlab STAR : 1000ul Channel Dispense (Single Step) - start;
2025-08-01 11:00:09.694 Microlab STAR : 1000ul Channel Dispense (Single Step) - complete;  > channel 3: Cos_96_DW_1mL_0002, A1, 50 uL > channel 4: Cos_96_DW_1mL_0002, B1, 100 uL > channel 5: Cos_96_DW_1mL_0002, C1, 150 uL > channel 6: Cos_96_DW_1mL_0002, D1, 200 uL
2025-08-01 11:00:09.699 Microlab STAR : 1000ul Channel Tip Eject (Single Step) - start;
2025-08-01 11:00:09.740 Microlab STAR : 1000ul Channel Tip Eject (Single Step) - complete;  > channel 1: Waste,  > channel 2: Waste,  > channel 3: Waste,  > channel 4: Waste,  > channel 5: Waste,  > channel 6: Waste,  > channel 7: Waste,  > channel 8: Waste, 
2025-08-01 11:00:09.750 Microlab STAR : 1000ul Channel Tip Pick Up (Single Step) - start;
2025-08-01 11:00:09.916 Microlab STAR : 1000ul Channel Tip Pick Up (Single Step) - complete;  > channel 3: STF_L_0001, 5 > channel 4: STF_L_0001, 6 > channel 5: STF_L_0001, 7 > channel 6: STF_L_0001, 8
2025-08-01 11:00:09.931 Microlab STAR : 1000ul Channel Aspirate (Single Step) - start;
2025-08-01 11:00:10.031 Microlab STAR : 1000ul Channel Aspirate (Single Step) - complete;  > channel 3: Cos_96_DW_1mL_0001, E1, 50 uL > channel 4: Cos_96_DW_1mL_0001, F1, 100 uL > channel 5: Cos_96_DW_1mL_0001, G1, 150 uL > channel 6: Cos_96_DW_1mL_0001, H1, 200 uL
2025-08-01 11:00:10.045 Microlab STAR : 1000ul Channel Dispense (Single Step) - start;
2025-08-01 11:00:10.075 Microlab STAR : 1000ul Channel Dispense (Single Step) - complete;  > channel 3: Cos_96_DW_1mL_0002, E1, 50 uL > channel 4: Cos_96_DW_1mL_0002, F1, 100 uL > channel 5: Cos_96_DW_1mL_0002, G1, 150 uL > channel 6: Cos_96_DW_1mL_0002, H1, 200 uL
2025-08-01 11:00:10.079 Microlab STAR : 1000ul Channel Tip Eject (Single Step) - start;
2025-08-01 11:00:10.108 Microlab STAR : 1000ul Channel Tip Eject (Single Step) - complete;  > channel 1: Waste,  > channel 2: Waste,  > channel 3: Waste,  > channel 4: Waste,  > channel 5: Waste,  > channel 6: Waste,  > channel 7: Waste,  > channel 8: Waste, 
2025-08-01 11:00:10.116 Microlab STAR : 1000ul Channel Tip Pick Up (Single Step) - start;
2025-08-01 11:00:10.268 Microlab STAR : 1000ul Channel Tip Pick Up (Single Step) - complete;  > channel 3: STF_L_0001, 9 > channel 4: STF_L_0001, 10 > channel 5: STF_L_0001, 11 > channel 6: STF_L_0001, 12
2025-08-01 11:00:10.280 Microlab STAR : 1000ul Channel Aspirate (Single Step) - start;
2025-08-01 11:00:10.373 Microlab STAR : 1000ul Channel Aspirate (Single Step) - complete;  > channel 3: Cos_96_DW_1mL_0001, A2, 50 uL > channel 4: Cos_96_DW_1mL_0001, B2, 100 uL > channel 5: Cos_96_DW_1mL_0001, C2, 150 uL > channel 6: Cos_96_DW_1mL_0001, D2, 200 uL
2025-08-01 11:00:10.387 Microlab STAR : 1000ul Channel Dispense (Single Step) - start;
2025-08-01 11:00:10.418 Microlab STAR : 1000ul Channel Dispense (Single Step) - complete;  > channel 3: Cos_96_DW_1mL_0002, A2, 50 uL > channel 4: Cos_96_DW_1mL_0002, B2, 100 uL > channel 5: Cos_96_DW_1mL_0002, C2, 150 uL > channel 6: Cos_96_DW_1mL_0002, D2, 200 uL
2025-08-01 11:00:10.422 Microlab STAR : 1000ul Channel Tip Eject (Single Step) - start;
2025-08-01 11:00:10.452 Microlab STAR : 1000ul Channel Tip Eject (Single Step) - complete;  > channel 1: Waste,  > channel 2: Waste,  > channel 3: Waste,  > channel 4: Waste,  > channel 5: Waste,  > channel 6: Waste,  > channel 7: Waste,  > channel 8: Waste, 
2025-08-01 11:00:10.460 Microlab STAR : 1000ul Channel Tip Pick Up (Single Step) - start;
2025-08-01 11:00:10.627 Microlab STAR : 1000ul Channel Tip Pick Up (Single Step) - complete;  > channel 3: STF_L_0001, 13 > channel 4: STF_L_0001, 14 > channel 5: STF_L_0001, 15 > channel 6: STF_L_0001, 16
2025-08-01 11:00:10.646 Microlab STAR : 1000ul Channel Aspirate (Single Step) - start;
2025-08-01 11:00:10.748 Microlab STAR : 1000ul Channel Aspirate (Single Step) - complete;  > channel 3: Cos_96_DW_1mL_0001, E2, 50 uL > channel 4: Cos_96_DW_1mL_0001, F2, 100 uL > channel 5: Cos_96_DW_1mL_0001, G2, 150 uL > channel 6: Cos_96_DW_1mL_0001, H2, 200 uL
2025-08-01 11:00:10.762 Microlab STAR : 1000ul Channel Dispense (Single Step) - start;
2025-08-01 11:00:10.788 Microlab STAR : 1000ul Channel Dispense (Single Step) - complete;  > channel 3: Cos_96_DW_1mL_0002, E2, 50 uL > channel 4: Cos_96_DW_1mL_0002, F2, 100 uL > channel 5: Cos_96_DW_1mL_0002, G2, 150 uL > channel 6: Cos_96_DW_1mL_0002, H2, 200 uL
2025-08-01 11:00:10.793 Microlab STAR : 1000ul Channel Tip Eject (Single Step) - start;
2025-08-01 11:00:10.819 Microlab STAR : 1000ul Channel Tip Eject (Single Step) - complete;  > channel 1: Waste,  > channel 2: Waste,  > channel 3: Waste,  > channel 4: Waste,  > channel 5: Waste,  > channel 6: Waste,  > channel 7: Waste,  > channel 8: Waste, 
2025-08-01 11:00:10.828 Microlab STAR : 1000ul Channel Tip Pick Up (Single Step) - start;
2025-08-01 11:00:10.917 Microlab STAR : 1000ul Channel Tip Pick Up (Single Step) - complete;  > channel 3: STF_L_0001, 17 > channel 4: STF_L_0001, 18
2025-08-01 11:00:10.930 Microlab STAR : 1000ul Channel Aspirate (Single Step) - start;
2025-08-01 11:00:10.984 Microlab STAR : 1000ul Channel Aspirate (Single Step) - complete;  > channel 3: Cos_96_DW_1mL_0001, A3, 50 uL > channel 4: Cos_96_DW_1mL_0001, B3, 100 uL
2025-08-01 11:00:10.997 Microlab STAR : 1000ul Channel Dispense (Single Step) - start;
2025-08-01 11:00:11.024 Microlab STAR : 1000ul Channel Dispense (Single Step) - complete;  > channel 3: Cos_96_DW_1mL_0002, A3, 50 uL > channel 4: Cos_96_DW_1mL_0002, B3, 100 uL
2025-08-01 11:00:11.028 Microlab STAR : 1000ul Channel Tip Eject (Single Step) - start;
2025-08-01 11:00:11.054 Microlab STAR : 1000ul Channel Tip Eject (Single Step) - complete;  > channel 1: Waste,  > channel 2: Waste,  > channel 3: Waste,  > channel 4: Waste,  > channel 5: Waste,  > channel 6: Waste,  > channel 7: Waste,  > channel 8: Waste,
```

---

## [Reply #3] bigcrab (@bigcrab)
*Posted: 2025-08-04T04:58:54.208Z*

Thanks! That solved the problem.

---
