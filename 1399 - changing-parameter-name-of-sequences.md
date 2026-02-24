# Changing parameter 'Name' of sequences

- **Topic URL:** https://labautomation.io/t/changing-parameter-name-of-sequences/1399
- **Topic ID:** 1399
- **Total Posts:** 7

---

## [Question #1] Martin (@Martin)
*Posted: 2023-04-17T12:34:06.366Z*

When a sequence is generated on the fly, it can be initialized by using the method ‘RemoveAll’ of HSLSeqLib Library. When this sequence is traced, its property Name equals the name used as input value for the method ‘RemoveAll’.  
However, when a submethod library is created with a method having a sequence as output parameter, the property ‘Name’ is ‘\_\_temp’ which makes tracability and troubleshooting in trace files unconvenient.

Is there a way to rename those sequences?

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-04-17T14:32:55.845Z*

[@Martin](/u/martin) - Yes, when sequences are instantiated as an output of a function (local submethod or SMT function) the default behavior of VENUS is to assign the name as ‘\_\_temp’. Because the function is generating a new sequence that didn’t exist before, VENUS has to instantiate it local to the function for it to exist. This happens ‘behind the scenes’ and as a default these sequences get autoassigned a placeholder value, which happens to be ‘\_\_temp’. This is a default feature for this specific scenario, and cannot be changed.

However, if a discrete name is desired you have a couple of options. When you use the ‘SeqCopySequence’ function to generate a copy or overwrite another sequence, the target sequence will inherit the name of the source sequence. In your case, you can also leverage the ‘SeqRemoveAll’ function you mentioned, in tandem with a copy to have your function output sequence inherit a name of your choosing. See the example below:

[![image](images/1399_001_bb9e4cb10f53d8e92523f2443bd7c9b924b217bf_2_525x500.png)

image987×940 93.3 KB](images/1399_001_bb9e4cb10f53d8e92523f2443bd7c9b924b217bf_2_525x500.png "image")

![image](images/1399_002_8e3a98a4d51e94d6a374d57d1ba5e72aa9df74ad.png)

In the above example, you are still left with an empty sequence, but one that has a name of your choosing. The position and labware data would need to be appended.

-Nick

---

## [Reply #3] Martin (@Martin)
*Posted: 2023-04-21T07:28:12.903Z*

awesome, [@NickHealy\_Hamilton](/u/nickhealy_hamilton), thank you a lot. This is exactly what I was looking for and an easy workaround that can be used in the beginning of each submethod where output sequences are used.

Best regards  
Martin

---

## [Reply #4] Victor Sanchez (@vsanchez)
*Posted: 2024-06-04T10:31:32.220Z*

I’m also looking to generate sequences on the fly with specific names rather than ‘\_\_temp’. The image shared is now a broken link. Could you confirm I understood the approach correctly:

Sub-Method 1 initialises empty sequence with name ‘egSeq1’ using ‘RemoveAll’ method. ‘egSeq1’ is populated with labwareID + pos values. Sub-Method 1 returns ‘egSeq1’ BUT its name is ‘\_\_temp’

Sub-Method 2 takes ‘\_\_temp’ as input and ‘SeqCopySequence’ method is used to rename ‘\_\_temp’ back to ‘egSeq1’

Thank you,  
Victor

---

## [Reply #5] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-06-04T15:12:22.491Z*

[@Stefan](/u/stefan) would it be possible to repair the URL for this image?

The lines of method editor captured in this screengrab should make the interpretation straightforward.

Thanks.

---

## [Reply #6] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-06-04T15:17:22.383Z*

Nevermind, I found it, but doesn’t look like I can edit the original post anymore. Here is the image:

[![image](images/1399_001_8badf9aa0a6a41d6b93a28699b75d1ea9562d95f_2_525x500.png)

image987×940 80.8 KB](images/1399_001_8badf9aa0a6a41d6b93a28699b75d1ea9562d95f_2_525x500.png "image")

-Nick

---

## [Reply #7] Stefan Golas (@Stefan)
*Posted: 2024-06-04T15:23:32.959Z*

I fixed it, I just added a line in between each of the image links, I guess that is necessary for multiple images. Not sure why you couldn’t edit though.

---
