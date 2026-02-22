# Labware orientation doesn't match the iSWAP's grip direction

- **Topic URL:** https://labautomation.io/t/labware-orientation-doesnt-match-the-iswaps-grip-direction/1434
- **Topic ID:** 1434
- **Total Posts:** 13

---

## [Question #1] Stefan Golas (@Stefan)
*Posted: 2023-04-24T21:56:34.679Z*

Hi,

I am trying to do a complex movement with the iSWAP to reach an off deck position. I apply a set of parameters to place the plate, but those same complex parameters fail when trying to retrieve the plate from the same position. Here is the error log:

2023-04-24 17:39:41> Microlab® STARlet : iSWAP Get Plate (Single Step) - start;  
2023-04-24 17:39:41> Microlab® STARlet : Main - error; An error occurred while running Vector. The error description is: One or more arguments are invalid. (Complex movement for iSWAP not possible. The labware orientation doesn’t match the iSWAP’s grip direction.) (0x28 - 0x1 - 0x3)

Here is my deck configuration, the position Im moving to is position 2.  

[![iswap](images/1434_001_59e73433a26758a27b5043dae1d8e3c20f77c84a_2_690x333.png)

iswap879×425 64.4 KB](images/1434_001_59e73433a26758a27b5043dae1d8e3c20f77c84a_2_690x333.png "iswap")

Any ideas?

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-04-24T22:45:20.522Z*

Hi Stefan,

Have you tried re-orienting the plate 180 so instead of A1 being in the top right corner, it’s in the bottom left? If you grip from position 1 from the top, then to reach the handoff spot, the plate will need to be oriented as I described.

-Eric

---

## [Reply #3] Stefan Golas (@Stefan)
*Posted: 2023-04-25T16:20:22.990Z*

Thanks,

That didn’t seem to do it.

Here’s what I’ve seen so far:

**Live Run**  
Get Plate with non-complex parameters  
Place Plate with complex, orientation = 2  
Get Plate with complex ← **This doesn’t work with any combination of settings, always the same error. Rotating or moving the plate to a different position doesn’t seem to make a difference.**

**Simulation**  
Get Plate with non-complex parameters  
Place Plate with complex, orientation = 2  
Get Plate with complex, orientation = 4  
Place plate with non-complex

---

## [Reply #4] Stefan Golas (@Stefan)
*Posted: 2023-04-25T16:45:16.529Z*

To recap I haven’t been able to get the iSWAP to pick up a plate with complex parameters with any settings, and always the same error. What are the conditions that trigger this error?

Main - error; An error occurred while running Vector. The error description is: One or more arguments are invalid. (Complex movement for iSWAP not possible. The labware orientation doesn’t match the iSWAP’s grip direction.)

---

## [Reply #5] Ben (@bp11)
*Posted: 2023-04-25T16:49:07.753Z*

Have you toggled the inverse grip function? I have a 2D barcode scanner integrated to the left of track 1. Anytime I pick up labware on deck I need inverse grip to be off, anytime I retrieve labware from this off-deck position, I need to switch my pickup step to the ‘Inverse Grip’  

[![Screenshot 2023-04-25 094009](images/1434_001_6f406a84768b406d9fc2c761787f5db62043e939_2_440x500.png)

Screenshot 2023-04-25 094009481×546 52.6 KB](images/1434_001_6f406a84768b406d9fc2c761787f5db62043e939_2_440x500.png "Screenshot 2023-04-25 094009")

Also, be sure your to check your Retract distance and Lift-up height values in your complex movement. If you want to outstretch you on the Get Plate or Place Plate, your Retract distance value must be > 138 mm and your lift height has to avoid any potential labware it would crash into.

---

## [Reply #6] Stefan Golas (@Stefan)
*Posted: 2023-04-25T17:13:25.690Z*

I’ll try that, thanks!

---

## [Reply #7] Stefan Golas (@Stefan)
*Posted: 2023-04-25T17:36:36.065Z*

It worked, thank you!!

---

## [Reply #8] Gareth Price (@Gareth)
*Posted: 2023-04-25T19:44:52.684Z*

It seems your plate location is in just the right spot that the normal iSWAP movements can’t reach it, by inverting the grip it must have changed the way it approaches the plate? Would be interesting to see the firmware logs.

---

## [Reply #9] Fang.x.4 (@Fang.x.4)
*Posted: 2024-11-22T21:50:29.119Z*

Hi all,

I ran into a similar question using the iSAWP: I have a deck layout as below and wanted to Get plate from position 1 and place it to the position 2 which is off deck  

[![image](images/1434_001_c1792c5dc0ef888c829fe92c9b4ee4c1e2952718_2_690x276.jpeg)

image1159×464 81.9 KB](images/1434_001_c1792c5dc0ef888c829fe92c9b4ee4c1e2952718_2_690x276.jpeg "image")

Here is the error message I kept getting:  
2024-11-22 16:45:29.492 Microlab® STAR / VANTAGE : iSWAP Get Plate (Single Step) - start;

2024-11-22 16:45:29.927 Microlab® STAR / VANTAGE : iSWAP Get Plate (Single Step) - complete;

2024-11-22 16:45:29.933 Microlab® STAR / VANTAGE : iSWAP Place Plate (Single Step) - start;

2024-11-22 16:45:29.965 Microlab® STAR / VANTAGE : iSWAP Place Plate (Single Step) - progress; Start error handling in walkaway mode (no dialog).

2024-11-22 16:45:29.965 Microlab® STAR / VANTAGE : iSWAP Place Plate (Single Step) - error; > iSWAP: 1, E:R0:27/00:Cancel

2024-11-22 16:45:29.965 Microlab® STAR / VANTAGE : Main - error; An error occurred while running Vector. The error description is: Step canceled. User-defined error handling will be used. ([R0: Main, Cannot reach the defined position. Check if the position reachable for each channel. On transport check if the labware is gripped in the right direction or plate is gripped with correct channels.]) (0x28 - 0x1 - 0x80a)

2024-11-22 16:45:29.966 Microlab® STAR / VANTAGE : iSWAP Place Plate (Single Step) - progress; Error automatically recovered depending of custom error configuration (Walk-Away).

2024-11-22 16:45:30.067 Microlab® STAR / VANTAGE : iSWAP Place Plate (Single Step) - complete with error; An error occurred while running Vector. The error description is: Step canceled. User-defined error handling will be used. ([R0: Main, Cannot reach the defined position. Check if the position reachable for each channel. On transport check if the labware is gripped in the right direction or plate is gripped with correct channels.]) (0x28 - 0x1 - 0x80a)

Have tried to adjust the positions of the positions of those labware, tried the on/off of Complex movement or Inverse Grip etc, neither of them worked…

Does anyone has any idea what else I could modify? I am all ears, Thank you!

---

## [Reply #10] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-11-22T22:06:24.028Z*

Can you let us know what the x/y/z vector coordinates are for that off-deck labware? Or you can upload a pkg of your method using [this link](https://download.hamiltonsupport.com/wl/?id=ztUaBHqQBnYresCYx5l1CG5rosE3ToFQ). Password is Hamilton23.

---

## [Reply #11] Fang.x.4 (@Fang.x.4)
*Posted: 2024-12-02T20:34:10.828Z*

Uploaded a zip file named XFtestwritting-diagnostics, thank you Eric!!

---

## [Reply #12] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-12-02T21:28:34.181Z*

Hi [@Fang.x.4](/u/fang.x.4) ,

I was able to reproduce and correct the error that you encountered. To correct, you need to mark the Right Side Cover as **Not Installed** within the **System Configuration Editor.**

[![image](images/1434_001_333192f8b0ce225aa114f0d94e94f60f8606feb2_2_690x185.png)

image1214×326 61.3 KB](images/1434_001_333192f8b0ce225aa114f0d94e94f60f8606feb2_2_690x185.png "image")

---

## [Reply #13] Fang.x.4 (@Fang.x.4)
*Posted: 2024-12-03T13:15:30.189Z*

Awesome it works now, thank you for your help Brandon!

---
