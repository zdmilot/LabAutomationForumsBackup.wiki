# StepReturn for 96 MPH

- **Topic URL:** https://labautomation.io/t/stepreturn-for-96-mph/5777
- **Topic ID:** 5777
- **Total Posts:** 2

---

## [Question #1] Nat (@Nat)
*Posted: 2025-03-26T15:46:15.850Z*

Hi all,

I am trying to use the HSLMlStarStepReturnLib to get the labware and position IDs from the 96 MPH. I have successful experience doing so with the span-8 in the past, so I tried replicating for the 96 MPH but to no avail. Below are snippets of my protocol in question:

[![Screenshot 2025-03-26 at 11.38.44 AM](images/5777_001_df6e8a3b9d1d79121023af8c69c7e1fabcc1c22c_2_690x228.png)

Screenshot 2025-03-26 at 11.38.44 AM898×298 202 KB](images/5777_001_df6e8a3b9d1d79121023af8c69c7e1fabcc1c22c_2_690x228.png "Screenshot 2025-03-26 at 11.38.44 AM")

[![Screenshot 2025-03-26 at 11.39.10 AM](images/5777_002_7553c9ffde1b6fcb850a9f7c151eb4a2d0dd87c7_2_616x500.jpeg)

Screenshot 2025-03-26 at 11.39.10 AM898×728 89.5 KB](images/5777_002_7553c9ffde1b6fcb850a9f7c151eb4a2d0dd87c7_2_616x500.jpeg "Screenshot 2025-03-26 at 11.39.10 AM")

Running in simulation, this is the error that I get which is self-explanatory:

[![Screenshot 2025-03-26 at 11.33.59 AM](images/5777_003_82fdb6bf49446ccc960d125bd702d0d4d30567f4.png)

Screenshot 2025-03-26 at 11.33.59 AM528×302 64 KB](images/5777_003_82fdb6bf49446ccc960d125bd702d0d4d30567f4.png "Screenshot 2025-03-26 at 11.33.59 AM")

```
2025-03-26 11:33:30> USER : Trace - complete; str_asp_recovery:  [07,A1[08,B1[15,A2[16,B2[23,A3[24,B3[31,A4[32,B4[39,A5[40,B5[47,A6[48,B6[55,A7[56,B7[63,A8[64,B8[71,A9[72,B9[79,A10[80,B10[87,A11[88,B11[95,A12[96,B12
2025-03-26 11:33:30> USER : Trace - complete; str_asp_return_position:  24
2025-03-26 11:33:30> USER : Trace - complete; str_dis_recovery:  [07,A1[08,B1[15,A2[16,B2[23,A3[24,B3[31,A4[32,B4[39,A5[40,B5[47,A6[48,B6[55,A7[56,B7[63,A8[64,B8[71,A9[72,B9[79,A10[80,B10[87,A11[88,B11[95,A12[96,B12
2025-03-26 11:33:30> USER : Trace - complete; str_dis_return_position:  24
2025-03-26 11:33:31> SYSTEM : Execute method - error; An error occurred while running Vector.  The error description is: C:\Program Files (x86)\HAMILTON\Library\HSLMlStarStepReturnLib.hsl(613) : StepReturn::GetLabwareId() The parameter is incorrect. (0x0 - 0x0 - 0x1) , 
2025-03-26 11:33:31> SYSTEM : Method has been aborted by the system - complete; 
2025-03-26 11:33:31> SYSTEM : Abort method - start;
```

Mind you, this setup works for my span-8 pipetting step; therefore, I’m guessing that using the step return functions for the 96 MPH is slightly different than the span-8, but I cannot wrap my head (pun not intended lol) around it.

Any thoughts?

-Nat

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-03-26T18:16:40.508Z*

Hi [@Nat](/u/nat) ,

You are right, the MPH does handle the returns slightly differently than the channels. You actually need to use a combination of the 3rd and 4th step return values to get both the Labware and the Position info.

[![image](images/5777_001_379caf144f5261853a7e0b403b1b13412c01c281.png)

image951×439 47.2 KB](images/5777_001_379caf144f5261853a7e0b403b1b13412c01c281.png "image")

```
2025-03-26 13:57:45.573 USER : Trace - complete; Asp 3:  0[01,00,00,0,100.0,Cos_96_DW_1mL_0001,
2025-03-26 13:57:45.573 USER : Trace - complete; Asp 4:  [01,A1[02,B1[03,C1[04,D1[05,E1[06,F1[07,G1[08,H1[09,A2[10,B2[11,C2[12,D2[13,E2[14,F2[15,G2[16,H2[17,A3[18,B3[19,C3[20,D3[21,E3[22,F3[23,G3[24,H3[25,A4[26,B4[27,C4[28,D4[29,E4[30,F4[31,G4[32,H4[33,A5[34,B5[35,C5[36,D5[37,E5[38,F5[39,G5[40,H5[41,A6[42,B6[43,C6[44,D6[45,E6[46,F6[47,G6[48,H6[49,A7[50,B7[51,C7[52,D7[53,E7[54,F7[55,G7[56,H7[57,A8[58,B8[59,C8[60,D8[61,E8[62,F8[63,G8[64,H8[65,A9[66,B9[67,C9[68,D9[69,E9[70,F9[71,G9[72,H9[73,A10[74,B10[75,C10[76,D10[77,E10[78,F10[79,G10[80,H10[81,A11[82,B11[83,C11[84,D11[85,E11[86,F11[87,G11[88,H11[89,A12[90,B12[91,C12[92,D12[93,E12[94,F12[95,G12[96,H12
2025-03-26 13:57:45.574 USER : Trace - complete; Disp 3:  0[01,00,00,0,100.0,Cos_96_DW_1mL_0002,
2025-03-26 13:57:45.574 USER : Trace - complete; Disp 4:  [01,A1[02,B1[03,C1[04,D1[05,E1[06,F1[07,G1[08,H1[09,A2[10,B2[11,C2[12,D2[13,E2[14,F2[15,G2[16,H2[17,A3[18,B3[19,C3[20,D3[21,E3[22,F3[23,G3[24,H3[25,A4[26,B4[27,C4[28,D4[29,E4[30,F4[31,G4[32,H4[33,A5[34,B5[35,C5[36,D5[37,E5[38,F5[39,G5[40,H5[41,A6[42,B6[43,C6[44,D6[45,E6[46,F6[47,G6[48,H6[49,A7[50,B7[51,C7[52,D7[53,E7[54,F7[55,G7[56,H7[57,A8[58,B8[59,C8[60,D8[61,E8[62,F8[63,G8[64,H8[65,A9[66,B9[67,C9[68,D9[69,E9[70,F9[71,G9[72,H9[73,A10[74,B10[75,C10[76,D10[77,E10[78,F10[79,G10[80,H10[81,A11[82,B11[83,C11[84,D11[85,E11[86,F11[87,G11[88,H11[89,A12[90,B12[91,C12[92,D12[93,E12[94,F12[95,G12[96,H12
```

Step return 3 will return you the labware id, volume, and any error/recovery information that was used, where step return 4 will give you the channel and well. Note that the values within step return 3 do not require a loop as there will be a single return for it. This is because the MPH will only access one labware, use one volume, and will only show one error for the whole MPH.

To get the wells, you have to use a different function than what you would expect. This is because it returns the values as two items per position. So, you need to use a step return function that gives you the second indexed item per position. GetBarcodePosition will return this for you:

[![image](images/5777_002_08d09f6c91ac4e3583ebae134557a67082251fdb.png)

image774×523 47.3 KB](images/5777_002_08d09f6c91ac4e3583ebae134557a67082251fdb.png "image")

```
2025-03-26 13:57:47.509 TRACELEVEL : TraceArraysFaceToFace - start;    -------------------------------------------------------------
2025-03-26 13:57:47.509 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [01]: Cos_96_DW_1mL_0001   Position Asp [01]: A1
2025-03-26 13:57:47.510 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [02]: Cos_96_DW_1mL_0001   Position Asp [02]: B1
2025-03-26 13:57:47.510 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [03]: Cos_96_DW_1mL_0001   Position Asp [03]: C1
2025-03-26 13:57:47.511 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [04]: Cos_96_DW_1mL_0001   Position Asp [04]: D1
2025-03-26 13:57:47.511 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [05]: Cos_96_DW_1mL_0001   Position Asp [05]: E1
2025-03-26 13:57:47.512 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [06]: Cos_96_DW_1mL_0001   Position Asp [06]: F1
2025-03-26 13:57:47.512 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [07]: Cos_96_DW_1mL_0001   Position Asp [07]: G1
2025-03-26 13:57:47.513 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [08]: Cos_96_DW_1mL_0001   Position Asp [08]: H1
2025-03-26 13:57:47.513 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [09]: Cos_96_DW_1mL_0001   Position Asp [09]: A2
2025-03-26 13:57:47.514 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [10]: Cos_96_DW_1mL_0001   Position Asp [10]: B2
2025-03-26 13:57:47.514 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [11]: Cos_96_DW_1mL_0001   Position Asp [11]: C2
2025-03-26 13:57:47.515 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [12]: Cos_96_DW_1mL_0001   Position Asp [12]: D2
2025-03-26 13:57:47.516 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [13]: Cos_96_DW_1mL_0001   Position Asp [13]: E2
2025-03-26 13:57:47.516 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [14]: Cos_96_DW_1mL_0001   Position Asp [14]: F2
2025-03-26 13:57:47.517 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [15]: Cos_96_DW_1mL_0001   Position Asp [15]: G2
2025-03-26 13:57:47.517 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [16]: Cos_96_DW_1mL_0001   Position Asp [16]: H2
2025-03-26 13:57:47.518 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [17]: Cos_96_DW_1mL_0001   Position Asp [17]: A3
2025-03-26 13:57:47.519 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [18]: Cos_96_DW_1mL_0001   Position Asp [18]: B3
2025-03-26 13:57:47.519 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [19]: Cos_96_DW_1mL_0001   Position Asp [19]: C3
2025-03-26 13:57:47.520 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [20]: Cos_96_DW_1mL_0001   Position Asp [20]: D3
2025-03-26 13:57:47.520 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [21]: Cos_96_DW_1mL_0001   Position Asp [21]: E3
2025-03-26 13:57:47.521 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [22]: Cos_96_DW_1mL_0001   Position Asp [22]: F3
2025-03-26 13:57:47.521 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [23]: Cos_96_DW_1mL_0001   Position Asp [23]: G3
2025-03-26 13:57:47.522 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [24]: Cos_96_DW_1mL_0001   Position Asp [24]: H3
2025-03-26 13:57:47.522 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [25]: Cos_96_DW_1mL_0001   Position Asp [25]: A4
2025-03-26 13:57:47.523 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [26]: Cos_96_DW_1mL_0001   Position Asp [26]: B4
2025-03-26 13:57:47.523 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [27]: Cos_96_DW_1mL_0001   Position Asp [27]: C4
2025-03-26 13:57:47.524 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [28]: Cos_96_DW_1mL_0001   Position Asp [28]: D4
2025-03-26 13:57:47.524 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [29]: Cos_96_DW_1mL_0001   Position Asp [29]: E4
2025-03-26 13:57:47.525 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [30]: Cos_96_DW_1mL_0001   Position Asp [30]: F4
2025-03-26 13:57:47.525 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [31]: Cos_96_DW_1mL_0001   Position Asp [31]: G4
2025-03-26 13:57:47.525 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [32]: Cos_96_DW_1mL_0001   Position Asp [32]: H4
2025-03-26 13:57:47.526 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [33]: Cos_96_DW_1mL_0001   Position Asp [33]: A5
2025-03-26 13:57:47.526 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [34]: Cos_96_DW_1mL_0001   Position Asp [34]: B5
2025-03-26 13:57:47.527 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [35]: Cos_96_DW_1mL_0001   Position Asp [35]: C5
2025-03-26 13:57:47.527 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [36]: Cos_96_DW_1mL_0001   Position Asp [36]: D5
2025-03-26 13:57:47.528 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [37]: Cos_96_DW_1mL_0001   Position Asp [37]: E5
2025-03-26 13:57:47.528 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [38]: Cos_96_DW_1mL_0001   Position Asp [38]: F5
2025-03-26 13:57:47.529 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [39]: Cos_96_DW_1mL_0001   Position Asp [39]: G5
2025-03-26 13:57:47.529 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [40]: Cos_96_DW_1mL_0001   Position Asp [40]: H5
2025-03-26 13:57:47.530 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [41]: Cos_96_DW_1mL_0001   Position Asp [41]: A6
2025-03-26 13:57:47.530 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [42]: Cos_96_DW_1mL_0001   Position Asp [42]: B6
2025-03-26 13:57:47.531 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [43]: Cos_96_DW_1mL_0001   Position Asp [43]: C6
2025-03-26 13:57:47.531 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [44]: Cos_96_DW_1mL_0001   Position Asp [44]: D6
2025-03-26 13:57:47.532 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [45]: Cos_96_DW_1mL_0001   Position Asp [45]: E6
2025-03-26 13:57:47.532 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [46]: Cos_96_DW_1mL_0001   Position Asp [46]: F6
2025-03-26 13:57:47.533 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [47]: Cos_96_DW_1mL_0001   Position Asp [47]: G6
2025-03-26 13:57:47.533 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [48]: Cos_96_DW_1mL_0001   Position Asp [48]: H6
2025-03-26 13:57:47.534 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [49]: Cos_96_DW_1mL_0001   Position Asp [49]: A7
2025-03-26 13:57:47.535 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [50]: Cos_96_DW_1mL_0001   Position Asp [50]: B7
2025-03-26 13:57:47.535 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [51]: Cos_96_DW_1mL_0001   Position Asp [51]: C7
2025-03-26 13:57:47.536 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [52]: Cos_96_DW_1mL_0001   Position Asp [52]: D7
2025-03-26 13:57:47.536 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [53]: Cos_96_DW_1mL_0001   Position Asp [53]: E7
2025-03-26 13:57:47.537 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [54]: Cos_96_DW_1mL_0001   Position Asp [54]: F7
2025-03-26 13:57:47.537 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [55]: Cos_96_DW_1mL_0001   Position Asp [55]: G7
2025-03-26 13:57:47.538 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [56]: Cos_96_DW_1mL_0001   Position Asp [56]: H7
2025-03-26 13:57:47.538 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [57]: Cos_96_DW_1mL_0001   Position Asp [57]: A8
2025-03-26 13:57:47.539 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [58]: Cos_96_DW_1mL_0001   Position Asp [58]: B8
2025-03-26 13:57:47.540 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [59]: Cos_96_DW_1mL_0001   Position Asp [59]: C8
2025-03-26 13:57:47.540 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [60]: Cos_96_DW_1mL_0001   Position Asp [60]: D8
2025-03-26 13:57:47.541 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [61]: Cos_96_DW_1mL_0001   Position Asp [61]: E8
2025-03-26 13:57:47.541 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [62]: Cos_96_DW_1mL_0001   Position Asp [62]: F8
2025-03-26 13:57:47.542 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [63]: Cos_96_DW_1mL_0001   Position Asp [63]: G8
2025-03-26 13:57:47.542 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [64]: Cos_96_DW_1mL_0001   Position Asp [64]: H8
2025-03-26 13:57:47.543 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [65]: Cos_96_DW_1mL_0001   Position Asp [65]: A9
2025-03-26 13:57:47.543 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [66]: Cos_96_DW_1mL_0001   Position Asp [66]: B9
2025-03-26 13:57:47.543 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [67]: Cos_96_DW_1mL_0001   Position Asp [67]: C9
2025-03-26 13:57:47.544 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [68]: Cos_96_DW_1mL_0001   Position Asp [68]: D9
2025-03-26 13:57:47.544 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [69]: Cos_96_DW_1mL_0001   Position Asp [69]: E9
2025-03-26 13:57:47.545 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [70]: Cos_96_DW_1mL_0001   Position Asp [70]: F9
2025-03-26 13:57:47.545 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [71]: Cos_96_DW_1mL_0001   Position Asp [71]: G9
2025-03-26 13:57:47.546 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [72]: Cos_96_DW_1mL_0001   Position Asp [72]: H9
2025-03-26 13:57:47.546 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [73]: Cos_96_DW_1mL_0001   Position Asp [73]: A10
2025-03-26 13:57:47.547 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [74]: Cos_96_DW_1mL_0001   Position Asp [74]: B10
2025-03-26 13:57:47.547 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [75]: Cos_96_DW_1mL_0001   Position Asp [75]: C10
2025-03-26 13:57:47.548 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [76]: Cos_96_DW_1mL_0001   Position Asp [76]: D10
2025-03-26 13:57:47.548 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [77]: Cos_96_DW_1mL_0001   Position Asp [77]: E10
2025-03-26 13:57:47.549 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [78]: Cos_96_DW_1mL_0001   Position Asp [78]: F10
2025-03-26 13:57:47.549 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [79]: Cos_96_DW_1mL_0001   Position Asp [79]: G10
2025-03-26 13:57:47.550 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [80]: Cos_96_DW_1mL_0001   Position Asp [80]: H10
2025-03-26 13:57:47.550 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [81]: Cos_96_DW_1mL_0001   Position Asp [81]: A11
2025-03-26 13:57:47.551 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [82]: Cos_96_DW_1mL_0001   Position Asp [82]: B11
2025-03-26 13:57:47.551 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [83]: Cos_96_DW_1mL_0001   Position Asp [83]: C11
2025-03-26 13:57:47.552 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [84]: Cos_96_DW_1mL_0001   Position Asp [84]: D11
2025-03-26 13:57:47.552 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [85]: Cos_96_DW_1mL_0001   Position Asp [85]: E11
2025-03-26 13:57:47.553 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [86]: Cos_96_DW_1mL_0001   Position Asp [86]: F11
2025-03-26 13:57:47.553 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [87]: Cos_96_DW_1mL_0001   Position Asp [87]: G11
2025-03-26 13:57:47.554 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [88]: Cos_96_DW_1mL_0001   Position Asp [88]: H11
2025-03-26 13:57:47.554 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [89]: Cos_96_DW_1mL_0001   Position Asp [89]: A12
2025-03-26 13:57:47.555 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [90]: Cos_96_DW_1mL_0001   Position Asp [90]: B12
2025-03-26 13:57:47.555 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [91]: Cos_96_DW_1mL_0001   Position Asp [91]: C12
2025-03-26 13:57:47.556 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [92]: Cos_96_DW_1mL_0001   Position Asp [92]: D12
2025-03-26 13:57:47.556 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [93]: Cos_96_DW_1mL_0001   Position Asp [93]: E12
2025-03-26 13:57:47.556 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [94]: Cos_96_DW_1mL_0001   Position Asp [94]: F12
2025-03-26 13:57:47.557 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [95]: Cos_96_DW_1mL_0001   Position Asp [95]: G12
2025-03-26 13:57:47.557 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Asp [96]: Cos_96_DW_1mL_0001   Position Asp [96]: H12
2025-03-26 13:57:47.558 TRACELEVEL : TraceArraysFaceToFace - complete; -------------------------------------------------------------
2025-03-26 13:57:47.580 TRACELEVEL : TraceArraysFaceToFace - start;    ---------------------------------------------------------------
2025-03-26 13:57:47.582 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [01]: Cos_96_DW_1mL_0002   Position Disp [01]: A1
2025-03-26 13:57:47.582 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [02]: Cos_96_DW_1mL_0002   Position Disp [02]: B1
2025-03-26 13:57:47.583 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [03]: Cos_96_DW_1mL_0002   Position Disp [03]: C1
2025-03-26 13:57:47.584 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [04]: Cos_96_DW_1mL_0002   Position Disp [04]: D1
2025-03-26 13:57:47.585 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [05]: Cos_96_DW_1mL_0002   Position Disp [05]: E1
2025-03-26 13:57:47.585 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [06]: Cos_96_DW_1mL_0002   Position Disp [06]: F1
2025-03-26 13:57:47.586 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [07]: Cos_96_DW_1mL_0002   Position Disp [07]: G1
2025-03-26 13:57:47.586 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [08]: Cos_96_DW_1mL_0002   Position Disp [08]: H1
2025-03-26 13:57:47.587 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [09]: Cos_96_DW_1mL_0002   Position Disp [09]: A2
2025-03-26 13:57:47.587 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [10]: Cos_96_DW_1mL_0002   Position Disp [10]: B2
2025-03-26 13:57:47.588 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [11]: Cos_96_DW_1mL_0002   Position Disp [11]: C2
2025-03-26 13:57:47.588 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [12]: Cos_96_DW_1mL_0002   Position Disp [12]: D2
2025-03-26 13:57:47.589 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [13]: Cos_96_DW_1mL_0002   Position Disp [13]: E2
2025-03-26 13:57:47.590 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [14]: Cos_96_DW_1mL_0002   Position Disp [14]: F2
2025-03-26 13:57:47.590 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [15]: Cos_96_DW_1mL_0002   Position Disp [15]: G2
2025-03-26 13:57:47.591 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [16]: Cos_96_DW_1mL_0002   Position Disp [16]: H2
2025-03-26 13:57:47.591 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [17]: Cos_96_DW_1mL_0002   Position Disp [17]: A3
2025-03-26 13:57:47.592 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [18]: Cos_96_DW_1mL_0002   Position Disp [18]: B3
2025-03-26 13:57:47.630 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [19]: Cos_96_DW_1mL_0002   Position Disp [19]: C3
2025-03-26 13:57:47.630 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [20]: Cos_96_DW_1mL_0002   Position Disp [20]: D3
2025-03-26 13:57:47.631 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [21]: Cos_96_DW_1mL_0002   Position Disp [21]: E3
2025-03-26 13:57:47.631 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [22]: Cos_96_DW_1mL_0002   Position Disp [22]: F3
2025-03-26 13:57:47.632 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [23]: Cos_96_DW_1mL_0002   Position Disp [23]: G3
2025-03-26 13:57:47.633 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [24]: Cos_96_DW_1mL_0002   Position Disp [24]: H3
2025-03-26 13:57:47.633 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [25]: Cos_96_DW_1mL_0002   Position Disp [25]: A4
2025-03-26 13:57:47.634 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [26]: Cos_96_DW_1mL_0002   Position Disp [26]: B4
2025-03-26 13:57:47.676 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [27]: Cos_96_DW_1mL_0002   Position Disp [27]: C4
2025-03-26 13:57:47.678 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [28]: Cos_96_DW_1mL_0002   Position Disp [28]: D4
2025-03-26 13:57:47.679 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [29]: Cos_96_DW_1mL_0002   Position Disp [29]: E4
2025-03-26 13:57:47.679 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [30]: Cos_96_DW_1mL_0002   Position Disp [30]: F4
2025-03-26 13:57:47.680 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [31]: Cos_96_DW_1mL_0002   Position Disp [31]: G4
2025-03-26 13:57:47.680 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [32]: Cos_96_DW_1mL_0002   Position Disp [32]: H4
2025-03-26 13:57:47.681 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [33]: Cos_96_DW_1mL_0002   Position Disp [33]: A5
2025-03-26 13:57:47.721 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [34]: Cos_96_DW_1mL_0002   Position Disp [34]: B5
2025-03-26 13:57:47.722 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [35]: Cos_96_DW_1mL_0002   Position Disp [35]: C5
2025-03-26 13:57:47.723 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [36]: Cos_96_DW_1mL_0002   Position Disp [36]: D5
2025-03-26 13:57:47.724 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [37]: Cos_96_DW_1mL_0002   Position Disp [37]: E5
2025-03-26 13:57:47.724 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [38]: Cos_96_DW_1mL_0002   Position Disp [38]: F5
2025-03-26 13:57:47.725 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [39]: Cos_96_DW_1mL_0002   Position Disp [39]: G5
2025-03-26 13:57:47.725 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [40]: Cos_96_DW_1mL_0002   Position Disp [40]: H5
2025-03-26 13:57:47.726 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [41]: Cos_96_DW_1mL_0002   Position Disp [41]: A6
2025-03-26 13:57:47.726 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [42]: Cos_96_DW_1mL_0002   Position Disp [42]: B6
2025-03-26 13:57:47.727 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [43]: Cos_96_DW_1mL_0002   Position Disp [43]: C6
2025-03-26 13:57:47.768 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [44]: Cos_96_DW_1mL_0002   Position Disp [44]: D6
2025-03-26 13:57:47.768 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [45]: Cos_96_DW_1mL_0002   Position Disp [45]: E6
2025-03-26 13:57:47.769 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [46]: Cos_96_DW_1mL_0002   Position Disp [46]: F6
2025-03-26 13:57:47.769 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [47]: Cos_96_DW_1mL_0002   Position Disp [47]: G6
2025-03-26 13:57:47.769 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [48]: Cos_96_DW_1mL_0002   Position Disp [48]: H6
2025-03-26 13:57:47.770 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [49]: Cos_96_DW_1mL_0002   Position Disp [49]: A7
2025-03-26 13:57:47.770 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [50]: Cos_96_DW_1mL_0002   Position Disp [50]: B7
2025-03-26 13:57:47.771 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [51]: Cos_96_DW_1mL_0002   Position Disp [51]: C7
2025-03-26 13:57:47.816 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [52]: Cos_96_DW_1mL_0002   Position Disp [52]: D7
2025-03-26 13:57:47.816 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [53]: Cos_96_DW_1mL_0002   Position Disp [53]: E7
2025-03-26 13:57:47.817 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [54]: Cos_96_DW_1mL_0002   Position Disp [54]: F7
2025-03-26 13:57:47.818 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [55]: Cos_96_DW_1mL_0002   Position Disp [55]: G7
2025-03-26 13:57:47.818 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [56]: Cos_96_DW_1mL_0002   Position Disp [56]: H7
2025-03-26 13:57:47.819 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [57]: Cos_96_DW_1mL_0002   Position Disp [57]: A8
2025-03-26 13:57:47.819 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [58]: Cos_96_DW_1mL_0002   Position Disp [58]: B8
2025-03-26 13:57:47.820 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [59]: Cos_96_DW_1mL_0002   Position Disp [59]: C8
2025-03-26 13:57:47.820 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [60]: Cos_96_DW_1mL_0002   Position Disp [60]: D8
2025-03-26 13:57:47.820 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [61]: Cos_96_DW_1mL_0002   Position Disp [61]: E8
2025-03-26 13:57:47.821 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [62]: Cos_96_DW_1mL_0002   Position Disp [62]: F8
2025-03-26 13:57:47.822 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [63]: Cos_96_DW_1mL_0002   Position Disp [63]: G8
2025-03-26 13:57:47.863 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [64]: Cos_96_DW_1mL_0002   Position Disp [64]: H8
2025-03-26 13:57:47.863 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [65]: Cos_96_DW_1mL_0002   Position Disp [65]: A9
2025-03-26 13:57:47.864 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [66]: Cos_96_DW_1mL_0002   Position Disp [66]: B9
2025-03-26 13:57:47.864 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [67]: Cos_96_DW_1mL_0002   Position Disp [67]: C9
2025-03-26 13:57:47.864 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [68]: Cos_96_DW_1mL_0002   Position Disp [68]: D9
2025-03-26 13:57:47.865 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [69]: Cos_96_DW_1mL_0002   Position Disp [69]: E9
2025-03-26 13:57:47.866 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [70]: Cos_96_DW_1mL_0002   Position Disp [70]: F9
2025-03-26 13:57:47.866 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [71]: Cos_96_DW_1mL_0002   Position Disp [71]: G9
2025-03-26 13:57:47.867 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [72]: Cos_96_DW_1mL_0002   Position Disp [72]: H9
2025-03-26 13:57:47.867 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [73]: Cos_96_DW_1mL_0002   Position Disp [73]: A10
2025-03-26 13:57:47.868 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [74]: Cos_96_DW_1mL_0002   Position Disp [74]: B10
2025-03-26 13:57:47.910 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [75]: Cos_96_DW_1mL_0002   Position Disp [75]: C10
2025-03-26 13:57:47.910 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [76]: Cos_96_DW_1mL_0002   Position Disp [76]: D10
2025-03-26 13:57:47.911 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [77]: Cos_96_DW_1mL_0002   Position Disp [77]: E10
2025-03-26 13:57:47.911 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [78]: Cos_96_DW_1mL_0002   Position Disp [78]: F10
2025-03-26 13:57:47.912 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [79]: Cos_96_DW_1mL_0002   Position Disp [79]: G10
2025-03-26 13:57:47.912 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [80]: Cos_96_DW_1mL_0002   Position Disp [80]: H10
2025-03-26 13:57:47.913 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [81]: Cos_96_DW_1mL_0002   Position Disp [81]: A11
2025-03-26 13:57:47.913 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [82]: Cos_96_DW_1mL_0002   Position Disp [82]: B11
2025-03-26 13:57:47.914 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [83]: Cos_96_DW_1mL_0002   Position Disp [83]: C11
2025-03-26 13:57:47.914 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [84]: Cos_96_DW_1mL_0002   Position Disp [84]: D11
2025-03-26 13:57:47.915 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [85]: Cos_96_DW_1mL_0002   Position Disp [85]: E11
2025-03-26 13:57:47.958 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [86]: Cos_96_DW_1mL_0002   Position Disp [86]: F11
2025-03-26 13:57:47.958 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [87]: Cos_96_DW_1mL_0002   Position Disp [87]: G11
2025-03-26 13:57:47.959 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [88]: Cos_96_DW_1mL_0002   Position Disp [88]: H11
2025-03-26 13:57:47.959 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [89]: Cos_96_DW_1mL_0002   Position Disp [89]: A12
2025-03-26 13:57:47.960 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [90]: Cos_96_DW_1mL_0002   Position Disp [90]: B12
2025-03-26 13:57:47.960 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [91]: Cos_96_DW_1mL_0002   Position Disp [91]: C12
2025-03-26 13:57:47.961 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [92]: Cos_96_DW_1mL_0002   Position Disp [92]: D12
2025-03-26 13:57:47.961 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [93]: Cos_96_DW_1mL_0002   Position Disp [93]: E12
2025-03-26 13:57:47.962 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [94]: Cos_96_DW_1mL_0002   Position Disp [94]: F12
2025-03-26 13:57:47.962 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [95]: Cos_96_DW_1mL_0002   Position Disp [95]: G12
2025-03-26 13:57:47.963 TRACELEVEL : TraceArraysFaceToFace - progress; Labware Disp [96]: Cos_96_DW_1mL_0002   Position Disp [96]: H12
2025-03-26 13:57:48.005 TRACELEVEL : TraceArraysFaceToFace - complete; ---------------------------------------------------------------
```

---
