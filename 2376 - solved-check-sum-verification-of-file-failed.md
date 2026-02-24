# [Solved] Check sum verification of file failed

- **Topic URL:** https://labautomation.io/t/solved-check-sum-verification-of-file-failed/2376
- **Topic ID:** 2376
- **Total Posts:** 13

---

## [Question #1] Nat (@Nat)
*Posted: 2023-11-01T01:56:19.831Z*

Hi all,

I came across this error when I was trying to save my method after using a HSL code on the Method Editor.

![Screen Shot 2023-10-31 at 9.41.12 PM](images/2376_001_f1a82ae2dc72a445baa10c01dfbb10e3d91e3203.png)

This error occurred after I made a change in one of my HSL code blocks and tried saving the method. What happened was that the first time I made a change to the code black, it gave me a syntax error. After I fixed the syntax error, I couldn’t save my method since this error popped up. So, I closed the program in hope of “restarting” my method but I can’t even access the method file anymore.

From what I could understand from related topics, I tried to disable checksum verification on the System Configuration Editor but it did not resolve the issue and, instead gave me another error. I hope I did not lose my method. ![:grimacing:](https://labautomation.io/images/emoji/twitter/grimacing.png?v=12 ":grimacing:")

Any help appreciated,  
Nat

---

## [Reply #2] Gareth Price (@Gareth)
*Posted: 2023-11-01T09:28:25.952Z*

I may be wrong in this, but when you made the change to the HSL counterpart of your method .med, the HSL method editor regenerated the checksum for that file, but your .med will still expect the old checksum, as it doesn’t know you have edited the HSL.

If you were to save the .med again, it will overwrite your edited HSL file. There are a few options available to you, such as making a new HSL file and importing that into your .med, or writing HSL in the .med itself, but what is better depends on your usage.

---

## [Reply #3] Nat (@Nat)
*Posted: 2023-11-01T12:35:13.061Z*

[@Gareth](/u/gareth)

Thank you for insight on the issue at hand. The only thing that is different from what you explained is that I was writing the HSL code directly in my .med file, which resulted in this error. So, by the logic you explained, if I were to save .hsl file again, the edited .med file will be overwritten?

-Nat

---

## [Reply #4] Gareth Price (@Gareth)
*Posted: 2023-11-01T17:45:30.529Z*

Oh, you wrote the HSL code in the med file? In that case you shouldn’t need to edit the HSL file then? I think the med updates the HSL file, but not the other way around, which is causing the mismatch.  
Gareth

---

## [Reply #5] Nat (@Nat)
*Posted: 2023-11-01T17:53:16.610Z*

[@Gareth](/u/gareth)

I see. In that case, then I still do not know how to resolve this issue because I cannot open the .med file anymore cause the checksum verification error keeps popping up.

-Nat

---

## [Reply #6] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-11-01T20:02:46.857Z*

Hi [@Nat](/u/nat),

Disable the checksum verification option in the System Configuration Editor under Security Settings, then try opening the method. If you don’t need Checksum Verification, then you can leave it disabled. Otherwise, make a change to the method, Save it, then turn Checksum Verification back on.

[![image](images/2376_001_504bdb6540e520a5e3e5b7aa35457baed6e88ea7_2_690x154.png)

image996×223 13.9 KB](images/2376_001_504bdb6540e520a5e3e5b7aa35457baed6e88ea7_2_690x154.png "image")

Thank you,  
Dan

---

## [Reply #7] Nat (@Nat)
*Posted: 2023-11-01T20:21:45.303Z*

Hi [@DanHartman\_Hamilton](/u/danhartman_hamilton)

Thank you for the response. I disabled the Checksum verification and tried to open the .med file on the Method Editor and received this error instead, which still prevents me from opening the .med file.

[![Screen Shot 2023-11-01 at 4.15.31 PM](images/2376_001_690b38ad1e9e72eced26a2f0bf5aabfd816859f2_2_690x329.png)

Screen Shot 2023-11-01 at 4.15.31 PM770×368 97.4 KB](images/2376_001_690b38ad1e9e72eced26a2f0bf5aabfd816859f2_2_690x329.png "Screen Shot 2023-11-01 at 4.15.31 PM")

-Nat

---

## [Reply #8] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-11-01T20:59:47.004Z*

This Data Definition error occurs when a key pairing is lost between the .med file and the .hsl file (or other supporting files required to make a method work). The best way to resolve this issue is to restore the method files from a backup, typically a package file that is exported during the programming process. Backing up regularly is highly suggested to avoid issues like these as well as be able to recover from problems that might occur in or outside of VENUS.

Thank you,  
Dan

---

## [Reply #9] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2024-01-15T19:30:42.809Z*

I know I’m late to the game, but I wanted to add to this.

Without your Method and exact copy of the HSL block you used to confirm, it sounds like you had an instance where an extra bracket was used ({ or }) or some other delimiter used by VENUS code analysis during the changes to the HSL Block. For example, leaving an un-paired open or closed bracket can make the parser think you’re closing off an outer block (such as Main) or leaving the HSL with an open block that results in mismatched code blocks. Since this essentially injects a direct copy of the HSL into the background HSL file, this can result in a Method that fails syntax checks and essentially corrupts the Method Editor’s ability to read the file to match the Step specific metadata. Once this is done, it can break the Method even after making the correction, if the HSL itself is now in a state of mismatched groupings.

Usually you can open the HSL file in HSL Method Editor directly and find the mistake, correct it, and save the HSL to make the Method functional again. It could be a missing semicolon, extra open/close parenthesis, or extra open/close bracket.

\*Note: Adding to this, generally Method Editor can catch most HSL mistakes made, including a mismatched set of brackets, but it’ll only discard your entire HSL block if it’s a critical mistake. If it’s just a semicolon or bracket, it will provide the error and expect you to correct it, but if you choose to Cancel instead, the incorrect code remains in the HSL Step and once that is saved and parsed, it may corrupt the Method. The actual implications depend on what the final HSL looks like when the code you created in the step is injected into the auto-generated HSL of the Method.

Thank you,  
William

---

## [Reply #10] Nat (@Nat)
*Posted: 2024-01-16T15:04:36.647Z*

I don’t recall the details of what happened since it was a while ago and it happened so fast, but I’m sure that is what happened to my method when adding I was the HSL code ![:grimacing:](https://labautomation.io/images/emoji/twitter/grimacing.png?v=12 ":grimacing:")

Thank you for the in-depth explanation of how the method and HSL file interact with one another!

-Nat

---

## [Reply #11] OftenConfusedProgrammer (@OftenConfusedProgrammer)
*Posted: 2024-05-08T19:14:07.502Z*

This just saved my method! Thank you ![:face_holding_back_tears:](https://labautomation.io/images/emoji/twitter/face_holding_back_tears.png?v=12 ":face_holding_back_tears:")

---

## [Reply #12] Francesco  (@Fra)
*Posted: 2025-02-18T11:18:09.834Z*

Hi,  
I know this is an old discussion…  
This is the approach I typically use to circumvent the issue. I’m curious if there’s a universal method to prevent this kind of error. If we don’t have a backup (.pkg) file, how can we resolve the issue?  
[@WilliamCham\_Hamilton](/u/williamcham_hamilton), based on your explanation, do you have any recommendations or tips during the programming phase to prevent the injection of an incorrect HSL from the method editor into the auto-generated HSL?  
Or perhaps there is a way to correct the HSL itself?

Thank you  
Fra

---

## [Reply #13] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2025-02-19T15:46:31.971Z*

Hi Fra,

The way to correct the HSL itself is in my original response:

![](images/2376_001_105_2.png) WilliamCham\_Hamilton:

> Usually you can open the HSL file in **HSL Method Editor** directly and find the mistake, correct it, and save the HSL to make the Method functional again. It could be a missing semicolon, extra open/close parenthesis, or extra open/close bracket.

Please note I called out “HSL Method Editor” and not just “Method Editor” as I was pointing to editing the Method’s HSL file and not the MED file.

Tips for addressing this potential scenario:

1. Keep regular backups.
2. When adding/editing HSL, make an extra backup copy if you don’t have regular backups.
3. Review your HSL fully before clicking OK.
4. You can always test your HSL in an HSL File first for syntax and other errors before pasting it into a Method’s HSL block.
5. Make a Submethod Library of HSL Functions if needed - this way if you make a mistake that does end up corrupting the file, it only impacts the Submethod Library.
6. Save before editing an HSL Block, if you get a syntax error, close the Method without saving it and reopen it.
7. Don’t Cancel out of an HSL Block when it reports a syntax error - correct it and use the OK button.

All that being said, I have not seen this issue in a long time, and I use HSL Blocks regularly. I might be more diligent now than before in checking my code before saving, but even when I wasn’t, it occurred so rarely that I’ve only seen it happen maybe 2-3 times in 13 years. As we couldn’t confirm exactly what happened in this case, I’m not even sure this was the cause here, so I wouldn’t consider this issue to be a likely frequent scenario.

Thank you,  
William

---
