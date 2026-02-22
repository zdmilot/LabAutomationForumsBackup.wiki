# Incorrect Channel Useage Error

- **Topic URL:** https://labautomation.io/t/incorrect-channel-useage-error/6113
- **Topic ID:** 6113
- **Total Posts:** 6

---

## [Question #1] Erik (@EH421)
*Posted: 2025-06-02T16:56:41.170Z*

I ran into an interesting problem where the channel useage on a method unexpectedly changed from 8 to 6 on the second loop of an aspirate and dispense loop and I’m curious if anyone else has experienced this or has some insight to why it might have occurred.

I have a method, that has run without error/issue for a few weeks now. The method looks at the source sequence and determines the number of tips needed to complete the sequence with reusing tips. It then picks up the tips (almost always 8 total) and draws from the 8 positions of an RGT trough before dispensing into the target labware. However, on a recent run I observed the STARlet pick up 8 tips but aspirate/dispense with 6 channels. On the next set of eight, the RGT positions became misaligned with the rest of the sequences and eventually ended in a fatal error with the method being aborted.

I’m at a loss at why this occurred since the code did not change during this time and had worked perfectly prior. Upon receiving this error, I looked at the code but could not determine a cause, and decided to run the method again without making any changes. This rerun proceeded as expected and the issue was not seen… ![:thinking:](https://labautomation.io/images/emoji/twitter/thinking.png?v=13 ":thinking:") To add to this, the code that controls this aspirate/dispense loop was run twice during the errored run. The first loop which pipets buffer 1, complete as intended (8 channels, 8 aspirates/dispense) but on the second pass of the loop it use 6 channels during the aspirates/dispenses for buffer 2 and encounter this error.

I’m uncertain why this issue occurred on this single run and not any others, and furthermore that it occurred on the second pass of the loop and not the first…

I’ve attached snippets of the loop that controls the aspirate/dispense, the trace file, and .csv file that the steps are read in from. Hopefully someone can provide guidance for this issue or see something I overlooked.

This loop is contained within another loop to process multiple buffers with the same code. The instrument picked up 8 tips as instructed, but then aspirated on 6 channels in remaining aspirate and dispenses. Obviously not all the code is shown due to limits in image size. More info here can be provided if needed.  

[![image](images/6113_001_a166327f61c740165b6f5ee13330f3d6a609d105_2_690x405.png)

image1333×783 72.7 KB](images/6113_001_a166327f61c740165b6f5ee13330f3d6a609d105_2_690x405.png "image")

This is the trace file for the above loop when the error occurred. On line 473 we can see that channel 1 used the unused positions (RGT\_Buffer\_2, 7 & RGT\_Buffer\_2, 8) from the last aspirate instead of position 1 & 2 **but** the the correct volume of 478.5uL. This is where the position sequences became misaligned. This continued until an index for an array position was request that did not exist resulting in the fatal error.  

[![image](images/6113_002_d5df99594ca531372c01171d19dad0252910db46.png)

image1902×892 52.2 KB](images/6113_002_d5df99594ca531372c01171d19dad0252910db46.png "image")

This is the CSV file read in to instruct the STARlet of the pipet steps. We can see that a RGT\_Buffer\_2 positions of 1-8 is request and should be processed in a group since we have 8 channels, but that is not what occurred. If we look at the volumes and example above in the trace file. The misalignment that occurred in the trace file (line 473) is a combination of index number 51 of csv that uses source position 7 and index number 53’s transfer volume.  

[![image](images/6113_003_fcf54fa1118e78da5170800dcddc39657eb41e29.png)

image1296×584 17.3 KB](images/6113_003_fcf54fa1118e78da5170800dcddc39657eb41e29.png "image")

I’m a bit concerned at the inability to reproduce or find the root cause of this issue since it appeared randomly in a working method and disappeared on a rerun. If this had occurred during the use of precious samples, those samples would have unrecoverable as well.

Hopefully, someone can see something that I might have overlooked and point me in a direction to prevent this from happening again. If additional information is needed, please let me know and I’ll provide what I can.

-EH421

---

## [Reply #2] Xianghua (@Xianghua)
*Posted: 2025-06-03T09:08:22.444Z*

Hi EH421,

In one project I worked on, the tips were also used in a similar way. However, I never encountered this kind of error after running the method for months. Therefore, I believe the issue might be caused by the settings in the “Loop” command.

Please uncheck “i\_seq\_TipType” in the Loop command at line 199.

In your case, I assume there are only 6 x 1000 µL tips remaining in i\_seq\_TipType after picking up the previous 8 x 1000 µL tips. Although i\_seq\_TipType is not directly used in this pipetting loop, it can still affect the channels used in the subsequent pipetting steps.

I have performed simulation runs and was able to reproduce similar issues.

Best regards,  
Xianghua

---

## [Reply #3] Jason DesRosiers (@JDesRo)
*Posted: 2025-06-03T13:16:01.569Z*

Can you pull the info from the USBComtrace for that run? Maybe there are additional clues there. Very bizarre behavior.

---

## [Reply #4] Erik (@EH421)
*Posted: 2025-06-03T14:15:09.371Z*

I can provide the USBComtrace file. I wasn’t able to see a way to attach the file to this reply post. What’s the best way to share the file?

---

## [Reply #5] Erik (@EH421)
*Posted: 2025-06-03T14:19:05.672Z*

This is very interesting. I agree that I should remove that i\_seq\_TipType from that loop as it’s not used. My recollection is that I was running low on tips, so it is completely possible I had 6 tips remaining. This could also explain why the issue didn’t occur on buffer 1 when the loop was run the first time but not the second time. I can’t recall if I replaced the 1000uL tips after this error or not, so that could be a reason the subsequent run worked.

Either way, I will try and replicate this scenario early next week and return with my findings.

Thank you.

---

## [Reply #6] Pascal Houtzager (@Pascal)
*Posted: 2025-06-18T06:40:17.452Z*

How is your errorhandling. Are we excluding channels on specific errors?

---
