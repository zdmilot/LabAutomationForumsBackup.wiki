# Error: CH:Pars::Item could not find a value for key AspirateSequence

- **Topic URL:** https://labautomation.io/t/error-ch-item-could-not-find-a-value-for-key-aspiratesequence/6402
- **Topic ID:** 6402
- **Total Posts:** 8

---

## [Question #1] Hans-Otto (@yunghans)
*Posted: 2025-08-07T13:42:13.771Z*

I am trying to import a method from my laptop to the lab-pc connected to the robot.  
The Venus-version on the laptop-pc is newer, and I have had some HSLPTLLib Problems previously when importing other methods from the laptop on to the lab-pc.

Can’t get it to work this time, and this is the Error:

[![IMG_0891](images/6402_001_e36244bbf5f0dbd568345e143887b281f71a9ebc_2_375x500.jpeg)

IMG\_08911920×2560 1.01 MB](images/6402_001_e36244bbf5f0dbd568345e143887b281f71a9ebc_2_375x500.jpeg "IMG_0891")

Has anyone encountered something similar previously?  
I suspect the HSLPTLLib, and After trying different versions of the Library I still can’t figure this one out.

Appreciate the help!

---

## [Reply #2] Hans-Otto (@yunghans)
*Posted: 2025-08-08T09:28:49.174Z*

RESOLVED:  
So I got it working on out newest Star robot (getting the HSLPTLLib Right and not affecting the other methods, since I have read here that not all of the Library versions are backwards compatible). This robot has the newest VENUS Version in the lab as well, but still older than the one on my laptop.

From there I thought: OK now I can Get it on the other one by exporting from this VENUS Version instead.

On the robot with the oldest Venus I now could see the method After Import so I was happy.  
However, that changed quickly when I received this Error:

[![IMG_0895](images/6402_001_0749eb0bc7b800d15949a624d7c255fa3130f197_2_375x500.jpeg)

IMG\_08951920×2560 809 KB](images/6402_001_0749eb0bc7b800d15949a624d7c255fa3130f197_2_375x500.jpeg "IMG_0895")

Tried different versions of this Lib as well, then the Error got Even Worse because it was now a Syntax Error. So I though well, then let’s Check out what this line says. So I opened the Lib and went to the line:

[![IMG_0896](images/6402_002_df38257408abfe1e6d1e98c5e7f996f0d2e2fc3b_2_375x500.jpeg)

IMG\_08961920×2560 717 KB](images/6402_002_df38257408abfe1e6d1e98c5e7f996f0d2e2fc3b_2_375x500.jpeg "IMG_0896")

Looked in the help file as well, but I couldnt figure it out.  
Since I have heard people Write that the undeclared identifier Error is somehow Linked with the HSLPTLLib and the Smart Steps (Pipette 3, and so on).

I then EXCHANGED THE SMART STEPS in the Editor. Meaning I just grabbed the built in Smart Step and put it instead of the smart step from the importer method.

Felt so Great that it worked, but I hope you guys avoid using two days on this by Reading this post instead!

---

## [Reply #3] Kent Quickstad (@HamiltonAndCheeseSandwich)
*Posted: 2026-01-22T19:35:27.169Z*

Hey, I’m having this same error when importing a method from Venus 4.5 to Venus 4.3.

Can you clarify how you resolved this by exchanging the smart steps in the editor? I’m not sure what that means since the AspirateSequence error window prevents the method itself from being edited.

Thanks!

---

## [Reply #4] Hans-Otto (@yunghans)
*Posted: 2026-01-22T21:17:14.822Z*

![](images/6402_001_966_2.png) yunghans:

> I then EXCHANGED THE SMART STEPS in the Editor. Meaning I just grabbed the built in Smart Step and put it instead of the smart step from the importer method.
>
> Felt so Great that it worked, but I hope you guys avoid using two days on this by Reading this post instead!

Replace the smart Steps in the method before transferring it to another version is the easiest way!

---

## [Reply #5] Kent Quickstad (@HamiltonAndCheeseSandwich)
*Posted: 2026-01-22T21:29:32.110Z*

Hmm, how did you replace the smart steps in method editor? I see a checkbox to disable/enable smartsteps in method editor, but you cannot add/remove this library like you can with HSLMthLib, for example.  
Thanks for your help, sorry I’m not understanding this step fully.

---

## [Reply #6] Hans-Otto (@yunghans)
*Posted: 2026-01-22T21:53:47.351Z*

Replacing the concrete smart step with single Steps.  
Meaning instead of using smart step aspirate/Dispense you should rather use the single Steps (tip Pick up, aspirate, Dispense, tip eject).

---

## [Reply #7] Kent Quickstad (@HamiltonAndCheeseSandwich)
*Posted: 2026-01-22T23:38:10.860Z*

Thank you. This is what I had to end up doing to resolve the error. Unfortunately, there were 8 different instances of the smart steps in the method, but all works for now. Appreciate the replies here.

---

## [Reply #8] Hans-Otto (@yunghans)
*Posted: 2026-01-23T07:14:58.134Z*

Happy to hear that it helped:)  
This is not the case every time, just certain directions don’t seem to work.

I figured out that I had to always make the fist method on the older robot with the older version.

I could transfer methods from B to A but not from A to B.

We will soon be upgrading both robots to Venus 6.3 and exactly the same version.![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=14 ":slight_smile:")

---
