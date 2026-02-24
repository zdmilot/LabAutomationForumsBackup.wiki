# Power Step Error

- **Topic URL:** https://labautomation.io/t/power-step-error/690
- **Topic ID:** 690
- **Total Posts:** 9

---

## [Question #1] Kabha (@Kabha)
*Posted: 2022-11-09T11:23:10.913Z*

Hi,  
I am trying to use power step (hit picking). When I run the method I get the error message, how can I solve it?  

[![Screenshot 2022-11-09 132117](images/690_001_0f136d174fef06c08c0cc25a223d49afec656161_2_690x475.png)

Screenshot 2022-11-09 132117773×533 53.8 KB](images/690_001_0f136d174fef06c08c0cc25a223d49afec656161_2_690x475.png "Screenshot 2022-11-09 132117")

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-11-09T14:28:10.238Z*

[@Kabha](/u/kabha) - Can you provide an export pkg of your method, as well as a copy of the worklist you are attempting to use? Seeing the details of your hit picking power step and the worklist will be required to see what is triggering the error, though it looks like an issue with the worklist.

You can upload the .pkg and worklist to [this](https://download.hamiltonsupport.com/wl/?id=fESmWtEStKJSPFtOeqUxFm8ZEfT5QIgR) shared folder.

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-11-09T14:35:19.517Z*

If you upload a trace file as well, that would be helpful so we can confirm the software version.

---

## [Reply #4] Kabha (@Kabha)
*Posted: 2022-11-09T16:28:17.397Z*

Thank,  
I have Upload the file and worklist

---

## [Reply #5] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-11-09T19:03:56.446Z*

[@Kabha](/u/kabha) - So the issue that triggered the error is how the transfer volume for the power step is being assigned.

When you used a variable as a parameter to assign the transfer volume, you had assigned that value to the name of a column in the worklist. Because that column name does not exist, the error you observed was triggered when VENUS attempted to open the file.

![image](images/690_001_caf8b154a1f3dfe7ce0513e52147a0ef61ecbec8.png)

If you want to assign your volume as a variable, and not via a worklist value, then you will want to leave that field blank (default) and assign it as a variable in the Pipetting Settings  
![image](images/690_002_7fc37fc438a33c0eb4e1fe0fbbc2a130499bfd00.png)  

[![image](images/690_003_d03f0767f09c994a562ae906e5bc87c77a7837e6_2_690x461.png)

image1039×695 45.8 KB](images/690_003_d03f0767f09c994a562ae906e5bc87c77a7837e6_2_690x461.png "image")

You will need to do this for both aspiration and dispense.

---

## [Reply #6] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-11-09T19:09:39.955Z*

Additionally, I see you are intending to pool multiple sample aliquots into a single container. You will want to append that sequence with additional positions, enough to match the amount of channels on your system, otherwise you will encounter an additional error (not enough sequence positions) when attempting the first transfer. You can simply add the same position multiple times to the target sequence you want to use.

Because you will be returning to the same target sequence positions at each dispense, you will want to toggle auto-increment off, under the dispense settings.

[![image](images/690_001_a8caf1379a9d7d39c5537cfc32a33061d3913f30_2_569x500.png)

image719×631 36.1 KB](images/690_001_a8caf1379a9d7d39c5537cfc32a33061d3913f30_2_569x500.png "image")

Otherwise your target sequence would need to consist of as many positions as total transfers for the power step (which will be dictated dynamically from the hit picking criteria applied to the worklist).

---

## [Reply #7] Kabha (@Kabha)
*Posted: 2022-11-10T13:21:13.041Z*

Thank you very much,  
I have another question: is there any way to aspirate different wells at the same time and dispense into one target (one well)?  
Because if I try this workflow and select only one well (target), the instrument uses only one channel. But if I select 8 wells (target), then the device uses 8 channels

---

## [Reply #8] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-11-10T14:46:53.187Z*

You will want to append that sequence with additional positions, enough to match the amount of channels on your system, by simply adding the same position multiple times to the target sequence you want to use.

Because you will be returning to the same target sequence positions at each dispense, you will want to toggle auto-increment off, under the dispense settings, otherwise the step will consume sequence positions and will need more available for subsequent steps.

[![image](images/690_001_a8caf1379a9d7d39c5537cfc32a33061d3913f30_2_569x500.png)

image719×631 36.1 KB](images/690_001_a8caf1379a9d7d39c5537cfc32a33061d3913f30_2_569x500.png "image")

---

## [Reply #9] day (@day)
*Posted: 2025-11-07T15:48:19.800Z*

you are a life saver for this, was losing my mind, thank you!

---
