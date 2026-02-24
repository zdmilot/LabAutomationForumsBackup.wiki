# What's the deal with FilFindFile and FilSearchPath?

- **Topic URL:** https://labautomation.io/t/whats-the-deal-with-filfindfile-and-filsearchpath/6161
- **Topic ID:** 6161
- **Total Posts:** 8

---

## [Question #1] Matt Spaziani (@spazianim)
*Posted: 2025-06-09T20:36:21.351Z*

Title says it all. I’m attempting to search for files using partial file names in a single directory. In the HSLFilLib, there is a submethod called FilFindFile. The Help section for this says it can use wildcard characters \* and ?, which is very useful for my purposes. However, it also says it is obsolete and that I should use FilSearchPath instead, which does NOT appear to work with wildcard characters.

Is there any harm in using FilFindFile? Or is there a way to use wildcard characters/search partial file names with FilSearchPath? Any guidance would be appreciated!

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-06-11T14:14:08.562Z*

Hi [@spazianim](/u/spazianim),

The FilSearchPath function does accept wildcard characters, it just doesn’t list it in the Help file. I ran tests with the \* and ? wildcards and was able to successfully return files and folders at the given directory/syntax. For example “C:\Program Files (x86)\Hamilton\Methods\\*.med” returned the first .med file in my Methods folder.

Can you share the syntax you tested for this function? Also, what version of VENUS are you using?

Thank you,  
Dan

---

## [Reply #3] Matt Spaziani (@spazianim)
*Posted: 2025-06-11T15:22:47.588Z*

Hey Dan! Thanks for the response.

I am using VENUS version 4.5.0.7977. Below is the code that I am using:

[![image](images/6161_001_ae6f2f5a7bea5a1ddaa32ac6d23572f3399dc1d5.png)

image822×155 15 KB](images/6161_001_ae6f2f5a7bea5a1ddaa32ac6d23572f3399dc1d5.png "image")

The input strings for FilSearchPath and FilFindFile are identical. However, when I run it, the path only comes back for FilFindFile:

[![image](images/6161_002_007c605318774804c95493d7fc8b899bd36abc1f.png)

image885×101 4.11 KB](images/6161_002_007c605318774804c95493d7fc8b899bd36abc1f.png "image")

This appears to be the case if the two submethods are run independently or if the I reverse the order of the submethods. Can you tell me if I’m missing something?

Thanks again!  
Matt

---

## [Reply #4] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-06-11T15:51:48.833Z*

Hi [@spazianim](/u/spazianim),

You aren’t missing anything. What you’re experiencing is differences in VENUS/HSL versioning. Since you’re on VENUS 4, you’re good to stick with using the FilFindFile function.

Thank you,  
Dan

---

## [Reply #5] Matt Spaziani (@spazianim)
*Posted: 2025-06-11T18:10:28.601Z*

Hey Dan,

Awesome - thanks for that info! I will stick to that for now.

Matt

---

## [Reply #6] MSMDG (@MSMDG)
*Posted: 2025-06-12T14:02:50.796Z*

Can you please share the library for this? Thank you

---

## [Reply #7] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-06-12T15:49:42.593Z*

Hi [@MSMDG](/u/msmdg),

The HSLFilLib is a default library that is installed alongside VENUS. You can find it in the “Hamilton\Library” folder.

Thank you,  
Dan

---

## [Reply #8] MSMDG (@MSMDG)
*Posted: 2025-06-13T08:32:55.421Z*

Thank you Dan

---
