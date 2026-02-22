# Error in resetting sequence?

- **Topic URL:** https://labautomation.io/t/error-in-resetting-sequence/3934
- **Topic ID:** 3934
- **Total Posts:** 10

---

## [Question #1] Nikolay (@Nikolay)
*Posted: 2024-07-01T16:42:18.804Z*

Hello,  
Could anyone advise on the problem I experience with sequences in Venus as per the screenshot please? I first fill 16 positions on plate A using 8ch head by setting end of sequence of this plate to 16 and iterating throuhg the plate. I then update the end of sequence to 96 so that the 96ch head could transfer the entire plate B to plate A, but this repeatedly triggers the error where Venus says “only 16 positions” are available on plate A. I don’t understand why that would be if I explicitly instruct start of seq = 1 and end of seq = 96 for plate A??  

[![image](images/3934_001_950cf1ca8caae4db37a8c6d5796d199270ccc025_2_294x500.png)

image428×727 51.6 KB](images/3934_001_950cf1ca8caae4db37a8c6d5796d199270ccc025_2_294x500.png "image")

---

## [Reply #2] Gareth Price (@Gareth)
*Posted: 2024-07-02T08:27:31.123Z*

If you use up all the positions in a sequence (i.e. from start to end), the “current” position will be 0, designating that it is completed.

You need to reset the sequence before setting the end position or update the “current” position to what you want to start from.

---

## [Reply #3] Nikolay (@Nikolay)
*Posted: 2024-07-02T16:21:59.798Z*

Hi [@Gareth](/u/gareth) , I already have “Set current position” = 1 and " Set end position" = 96 - this returns the error I mentioned. Is there anyhting I’m missing?

[![image](images/3934_001_11539e841564a24a3d82bf14ce8ae5c8846f3f7c.png)

image634×501 35.6 KB](images/3934_001_11539e841564a24a3d82bf14ce8ae5c8846f3f7c.png "image")

---

## [Reply #4] labrat (@labrat)
*Posted: 2024-07-02T17:10:59.859Z*

Your sequence is getting reset to be at position 1, but it if isn’t initially defined with more than 16, the effective end position cannot be greater than 16. It is getting “set” to 96, but that just sets it to the max number possible. Here’s a screenshot of the help page for that step:

![image](images/3934_001_b140f0252b5ce7a97d82bd55b3dc378ff44b1ff5.png)

There’s a few different ways to work around it, but here’s what first came to mind:  
A—Add positions to the end of ML\_STAR.plate\_input after the loop (setting the position to 1 shouldn’t be necessary since you’re resetting after the loop)  
B—Define ML\_STAR.plate\_input with 96 positions, set the end to 16 before your loop, then set the end back to 96 after the loop  
C—Set up two sequences on ML\_STAR.plate\_input, one with 16 positions and one with 96 positions, no resetting required  
D—Like B but less versatile, if you’re always using an 8 channel system you can hardcode it a bit. Define ML\_STAR.plate\_input as 96 positions instead of 16, set your loop to run 2x, and reset the sequence at the end of the loop before using the MPH

---

## [Reply #5] Pascal Houtzager (@Pascal)
*Posted: 2024-07-03T06:32:50.416Z*

If your goal is to simply get the whole sequence.

Use the default sequence library, look for reset sequence. Use that to reset your sequence.That way you reset current, used, max and count.

To understand what is happening I would add a trace both after your loop, before your loop and before the error point. Just to understand what is going on.

---

## [Reply #6] Nikolay (@Nikolay)
*Posted: 2024-07-03T12:57:05.931Z*

[@labrat](/u/labrat) thank you ! I think my current method would be your option B actually, and that doesn’t seem to work. C is problematic because the length of sequence is defined by user input, so could be 8, 16, 48 etc. D is not applicable, because I need (prefer?) to use a combination of 8ch and 96ch heads . I haven’t tried A, the fix from [@Pascal](/u/pascal) seems to work - SeeqReset from the Seq library.

---

## [Reply #7] Nikolay (@Nikolay)
*Posted: 2024-07-03T12:59:11.512Z*

That worked! thank you very much [@Pascal](/u/pascal) . I modified my method as per the screenshot below and that did the trick. What I don’t quite understand, if why this command is required, given that the loop had been configured to reset the sequence before and after the loop anyway…

[![image](images/3934_001_543044faa8846a3e15cbaed6d364a622bdd88d88_2_690x323.png)

image1086×509 57.5 KB](images/3934_001_543044faa8846a3e15cbaed6d364a622bdd88d88_2_690x323.png "image")

---

## [Reply #8] Pascal Houtzager (@Pascal)
*Posted: 2024-07-08T09:13:33.960Z*

It would help by inserting some traces here.

I suspect you are using automatic counting, so this should count your used positions based upon the consumed positions. Normally it should be reset then properly.

Check if you are resetting the correct sequence (In particular, check if you do not have a local sequence and a task local sequence with the same name, and you are resetting the wrong sequence)

---

## [Reply #9] Nikolay (@Nikolay)
*Posted: 2024-07-12T12:33:57.198Z*

[@Pascal](/u/pascal) I can’t attach pdfs but here are screenshots of the simplified method which has the same behavious as the main method and the traces from simulation.

A) lines 16, 17, 18 disabled - returns error on second fill  
B) line 16 enabled, 17+18 disabled - works fine  
C) line 16 disabled, 17+18 enabled - does not work  
D) line 16 disabled, 18+17 enabled (and swapped) - does not work

example of error message trace is on another screen

[![image](images/3934_001_6d0b7c5c37d046e95e015868341d1ea228bbe7ed_2_460x500.png)

image1109×1203 109 KB](images/3934_001_6d0b7c5c37d046e95e015868341d1ea228bbe7ed_2_460x500.png "image")

  

[![image](images/3934_002_dc2dc2c05b710544ec6b0a5d69700902c09a0c74_2_339x500.png)

image762×1122 138 KB](images/3934_002_dc2dc2c05b710544ec6b0a5d69700902c09a0c74_2_339x500.png "image")

  

[![image](images/3934_003_5d5ebc15e3b9d88d45bc2026901dfec143ec41e7_2_351x500.png)

image768×1094 138 KB](images/3934_003_5d5ebc15e3b9d88d45bc2026901dfec143ec41e7_2_351x500.png "image")

---

## [Reply #10] Pascal Houtzager (@Pascal)
*Posted: 2024-07-15T07:39:49.986Z*

Hi Nikolay,

You are running a MPH. It is important to understand that a 96/384 MPH should always contain 96/384 positions in the sequence, regardless if you are using them. It’s a bit of a turndown ofcourse if you wish to use " column" pickup, but for this the VirtualLabwareV2 a handy tool.

Back to your issue :  
Your loop at line 13 runs through the whole sequence, is this what you are aiming for? I presume you do a multi dispense here. You then perform the last dispense + tip eject. This should work for that.

The reset sequence at line 16 works because you reset your current position to 1, your end position to 96 and max positions, resulting in a useful sequence, the lines 17 and 18 only care for the start and end position,

[![image](images/3934_001_96ba2ddefd1857acb5849f43999f21fd459f3b33.png)

image692×172 3.32 KB](images/3934_001_96ba2ddefd1857acb5849f43999f21fd459f3b33.png "image")

[![image](images/3934_002_c9922d05a4c0f609d7231ed7607fec70f2d66044.png)

image1305×57 2.21 KB](images/3934_002_c9922d05a4c0f609d7231ed7607fec70f2d66044.png "image")

These numbers (above small image) will be reset to their original values.

---
