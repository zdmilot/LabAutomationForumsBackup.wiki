# Using STAR MPH96 Tools multiple times in one run (Resolved)

- **Topic URL:** https://labautomation.io/t/using-star-mph96-tools-multiple-times-in-one-run-resolved/2593
- **Topic ID:** 2593
- **Total Posts:** 8

---

## [Question #1] Nat (@Nat)
*Posted: 2023-12-11T18:36:52.173Z*

Hello everyone, I know I recently created another post in this forum. It doesn’t help when I’m doing multiple things at a time. ![:sweat_smile:](https://labautomation.io/images/emoji/twitter/sweat_smile.png?v=12 ":sweat_smile:")

For context, I am using the STAR MPH96 Tool library multiple times to pick up tips offset in one of my method. My method is divided into two protocols (protocol #1 and protocol #2), and each protocol is using the same library except with different tip and labware sequences. When I run each protocol individually (i.e. protocol #1 is enabled but protocol #2 is disabled), the library works perfectly. However, an error occurs when I run both of them together (i.e. protocol #1 and #2 are enabled).

[![Screen Shot 2023-12-11 at 1.28.40 PM](images/2593_001_b2865657fd68b672c6df1f0e730ef42be4cadc33_2_345x157.png)

Screen Shot 2023-12-11 at 1.28.40 PM758×346 84.2 KB](images/2593_001_b2865657fd68b672c6df1f0e730ef42be4cadc33_2_345x157.png "Screen Shot 2023-12-11 at 1.28.40 PM")

When running both protocols together, protocol #1 runs smoothly and then protocol #2 starts to run smoothly before this error occurs when it comes to the last set of tips. Interestingly, when I flip the protocols in the order of run (i.e. protocol #2 runs first and protocol #1 runs second), the same behavior and error occurs. I tried multiple trouble-shootings, including moving my arrays around, but I am running out of ideas.

I’m not sure if the context I provided is enough to pinpoint the problem but I was wondering if anyone else had successfully used this library multiple times in one method and, thus, could give some feedback.

As always, any help or advice is greatly appreciated

-Nat

---

## [Reply #2] Yass (@Yass)
*Posted: 2023-12-11T19:48:19.630Z*

Hi,

I can’t give you a complete answer but you can open up the library and go to the line of error specified to try and understand why the array referenced is out of bounds. That should help you troubleshoot.  
From there you can have different options to make sure you are targeting an existing sequence.

If no one else respond I’ll get a look tomorrow at the library to try to give you a better answer.

Regards,

---

## [Reply #3] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2023-12-11T19:57:41.179Z*

Hi [@Nat](/u/nat) ,

In both protocols are they using same sequence for the offset? Or do you have two different offset sequences?

---

## [Reply #4] Stefan Golas (@Stefan)
*Posted: 2023-12-11T20:00:21.665Z*

I strongly suspect its a variable scope issue for a sequence object you are iterating over. Somehow you are reusing the same sequence variable across methods/ protocols. This could be an issue inside the .smt method as well, as I believe submethods within an smt all share the same variable scope. If anyone knows better correct me if I’m wrong, but that is what I inferred from the line numbering incrementing across submethods within an smt.

---

## [Reply #5] Nat (@Nat)
*Posted: 2023-12-11T20:25:37.850Z*

Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) ,

Both protocols have different sequences (tip support, tips, and source/destination sequences), tip counter string, and variables for calculating number of rows for offset. I will note that I am using the same labwares in both protocols but have created different sequences respectively. Further looking into the problem, the error is occurring within the CleanUpTips submethod of the library. When I disabled the CleanUpTips function, both protocols ran smoothly. Of course, it is a necessity for using this function for my method. Any thoughts on this?

[![Screen Shot 2023-12-11 at 3.12.05 PM](images/2593_001_6afb294e54de2eeafd78a2d05546efb82f6258ce_2_345x246.jpeg)

Screen Shot 2023-12-11 at 3.12.05 PM1714×1226 230 KB](images/2593_001_6afb294e54de2eeafd78a2d05546efb82f6258ce_2_345x246.jpeg "Screen Shot 2023-12-11 at 3.12.05 PM")

---

## [Reply #6] bowlineknot (@bowlineknot)
*Posted: 2023-12-11T23:34:57.030Z*

I recommend tracing your array of sequences and index before you get to that function and see what values you get. For me the most common mistake I do is inputting a wrong index value, or reference an array value that is not there.

---

## [Reply #7] Stefan Golas (@Stefan)
*Posted: 2023-12-11T23:50:48.879Z*

Perhaps if you shared the method so that someone could reproduce the error themselves they could catch something that was overlooked

---

## [Reply #8] Nat (@Nat)
*Posted: 2023-12-12T00:50:38.512Z*

Hello everyone,

I want to thank all of you for your help and suggestion! [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) reached out to me via PM and the issue was resolved! The issue was less of an array/sequence error but more of where the CleanUpTips was placed in the method. Originally, the CleanUpTips step was within the loop with the other associated functions and steps (since I was stamping multiple plates at a time). The error stop occurring when the CleanUpTip step was placed outside the loop, after all of the steps. Although it’s intriguing how the placement of the CleanUpTips step does not matter when there’s only one loop but matters a lot when there’s multiple loops. ![:woman_shrugging:](https://labautomation.io/images/emoji/twitter/woman_shrugging.png?v=12 ":woman_shrugging:") Either way, I am pleased with the results ![:slightly_smiling_face:](https://labautomation.io/images/emoji/twitter/slightly_smiling_face.png?v=12 ":slightly_smiling_face:")

---
