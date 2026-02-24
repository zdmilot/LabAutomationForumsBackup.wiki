# HHS Troubleshooting

- **Topic URL:** https://labautomation.io/t/hhs-troubleshooting/5124
- **Topic ID:** 5124
- **Total Posts:** 7

---

## [Question #1] Nat (@Nat)
*Posted: 2024-11-21T18:43:55.653Z*

Hello everyone,

I was wondering if there’s any additional documentation of connecting the HHS (Vantage on Venus)? I tried connecting to the device to no avail for the past couple of days to no avail. At this point, I am not sure if the problem is due to a physical connection or a method issue. The device does work and it worked with the previous instrument (Microlab STAR plus).

I downloaded the HHS driver from this forum and copied the example protocol to initialize and run the device. The HHS is connected to the only node in the back of the Vantage that it can fit. Below is my example method and the trace file of the error that I cannot decipher its meaning (I tried both node 1 and 2). I also tried running the example protocol and the same issue occurs.

[![Screenshot 2024-11-21 at 1.37.38 PM](images/5124_001_a8da935c329f5b6e4f181be94c2356db90525be0_2_345x163.png)

Screenshot 2024-11-21 at 1.37.38 PM704×334 185 KB](images/5124_001_a8da935c329f5b6e4f181be94c2356db90525be0_2_345x163.png "Screenshot 2024-11-21 at 1.37.38 PM")

```
2024-11-21 13:28:42> SYSTEM : HSLHamHeaterShakerLib - progress; Version: V4.4
2024-11-21 13:28:42> SYSTEM : HSLHamHeaterShakerLib - CreateStarDevice - start; 
2024-11-21 13:28:42> SYSTEM : HSLHamHeaterShakerLib::SendToStar - progress; Send message = T2QU
2024-11-21 13:28:42> Microlab® Star with Venus on Vantage : Firmware Command (Single Step) - start;
2024-11-21 13:28:42> Microlab® Star with Venus on Vantage : Firmware Command (Single Step) - complete;  > QU: er01/30
2024-11-21 13:28:42> SYSTEM : HSLHamHeaterShakerLib::SendToStar - progress; Received answere = T2QUer30
2024-11-21 13:28:42> SYSTEM : HSLHamHeaterShakerLib - CreateStarDevice - complete with error; Unknown command.
2024-11-21 13:28:42> SYSTEM : HSLHamHeaterShakerLib::SendToStar - progress; Send message = T2QW
2024-11-21 13:28:42> Microlab® Star with Venus on Vantage : Firmware Command (Single Step) - start;
2024-11-21 13:28:42> Microlab® Star with Venus on Vantage : Firmware Command (Single Step) - complete;  > QW: er01/30
2024-11-21 13:28:42> SYSTEM : HSLHamHeaterShakerLib::SendToStar - progress; Received answere = T2QWer30
2024-11-21 13:28:42> SYSTEM : HSLHamHeaterShakerLib - CreateStarDevice - complete with error; Unknown command.
```

I also tried power cycling the instrument too.

Any help is appreciated as always,

-Nat

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-11-27T16:55:36.373Z*

Hi [@Nat](/u/nat)

For VANTAGE, HHS devices must be use USB for communication. The STAR periphery TCC power supplies that can be used for both HHS power and comms are designed only for STAR hardware, so using equivalent commands won’t work.

You will need to connect set the dipswitch at the bottom of the HHS to 0, connect the HHS to the controlling PC with a USB cable, and connect the power supply cable to either a HHS control box or the VANTAGE periphery box using an adapter cable.

Control box as power supply:

[![image](images/5124_001_7ed430b95e2b95df8a20154ae0539638f880a4af_2_497x500.jpeg)

image916×920 158 KB](images/5124_001_7ed430b95e2b95df8a20154ae0539638f880a4af_2_497x500.jpeg "image")

Periphery box as power supply:

[![image](images/5124_002_0441ff0a67477771ac240c4115863878d6f7bfa4_2_517x369.jpeg)

image797×570 71.3 KB](images/5124_002_0441ff0a67477771ac240c4115863878d6f7bfa4_2_517x369.jpeg "image")

Regarding VENUS, you will need to use the following command to connect to and initialize the HHS, the rest of the steps are the same:

[![image](images/5124_003_d732593fd7a1e17a027126cfc542ecde2fc46ff0.png)

image904×398 14.3 KB](images/5124_003_d732593fd7a1e17a027126cfc542ecde2fc46ff0.png "image")

Hope this helps.

-Nick

---

## [Reply #3] Nat (@Nat)
*Posted: 2024-12-02T15:55:45.480Z*

Hi [@NickHealy\_Hamilton](/u/nickhealy_hamilton)

Thank you so much for the explanation as we would have not guessed that ![:sweat_smile:](https://labautomation.io/images/emoji/twitter/sweat_smile.png?v=12 ":sweat_smile:")

Does Hamilton sell the adaptor cable and, if so, what is the part number so I can reach out to my sales rep?

Thank you,

-Nat

---

## [Reply #4] Nat (@Nat)
*Posted: 2024-12-11T21:00:01.608Z*

Hi,

I was wondering if anyone knows the difference between HHS p/n 199034 and p/n 199018? They both look the same with some slight differences in coloration of the material. I am experiencing problems connecting the 199034 model to the STAR TCC slots. Neither slot is working with the 199034 model but is working fine with the 199018 model.

I want to rule out the possibility that the issue is due to the model number in such that I need a Hamilton Heater Shaker Control Box instead. Below is the snippet of the trace file:

```
2024-12-11 15:41:20> USER : Trace - complete; ML_STAR 1
2024-12-11 15:41:20> SYSTEM : HSLHamHeaterShakerLib - progress; Version: V4.4
2024-12-11 15:41:20> SYSTEM : HSLHamHeaterShakerLib - CreateStarDevice - start; 
2024-12-11 15:41:20> SYSTEM : HSLHamHeaterShakerLib::SendToStar - progress; Send message = T1QU
2024-12-11 15:41:20> Microlab® STARplus : Firmware Command (Single Step) - start;
2024-12-11 15:41:22> Microlab® STARplus : Firmware Command (Single Step) - complete;  > QU: er10
2024-12-11 15:41:22> SYSTEM : HSLHamHeaterShakerLib::SendToStar - progress; Received answere = T1QUer10
2024-12-11 15:41:22> SYSTEM : HSLHamHeaterShakerLib - CreateStarDevice - complete with error; No communication to CAN node.
2024-12-11 15:41:22> SYSTEM : HSLHamHeaterShakerLib::SendToStar - progress; Send message = T1QW
2024-12-11 15:41:22> Microlab® STARplus : Firmware Command (Single Step) - start;
2024-12-11 15:41:24> Microlab® STARplus : Firmware Command (Single Step) - complete;  > QW: er10
2024-12-11 15:41:24> SYSTEM : HSLHamHeaterShakerLib::SendToStar - progress; Received answere = T1QWer10
2024-12-11 15:41:24> SYSTEM : HSLHamHeaterShakerLib - CreateStarDevice - complete with error; No communication to CAN node.
2024-12-11 15:41:24> USER : Trace - complete; Function CreateStarDevice() failed
2024-12-11 15:41:24> SYSTEM : Method has been aborted by the method - complete; 
2024-12-11 15:41:24> SYSTEM : Abort method - start;
```

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-12-12T15:07:51.601Z*

What are the DIP-Switches set to for each device?

DIP-Switch Settings if 1 or 2 HAMILTON Heater Shakers are installed:

| **HHS​** | **​Rotary DIP-Switch** |
| --- | --- |
| ​HHS1, connected to TCC1 | ​5 |
| ​HHS2, connected to TCC2 | ​6 |

The rotary DIP-Switch is located on the underside of the HHS and is accessible by opening a metal cover.​

![image](images/5124_001_f579c5325b7674e5b0b9085f6a21a19237ed7207.jpeg)

---

## [Reply #6] Nat (@Nat)
*Posted: 2024-12-12T19:42:07.795Z*

Hi [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)

Thank you for the guidance! I have followed through with setting up the proper DIP-Switch. The 199018 model was already at the right DIP-Switch unlike the 199034 model (it was originally set to 3). However, I am still not getting any connection. I tried different combinations of the TCC slot and DIP-Switch to no avail ![:slightly_frowning_face:](https://labautomation.io/images/emoji/twitter/slightly_frowning_face.png?v=12 ":slightly_frowning_face:") Perhaps the device is not working unless you have any other recommendation.

---

## [Reply #7] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-12-12T20:07:00.879Z*

I’m not sure what else to try - was it working before?

If your system is under warranty or contract, then you can call the Hamilton Service Hotline: 1-800-527-5269 or email [roboticservice@hamiltoncompany.com](mailto:roboticservice@hamiltoncompany.com) for further support.

---
