# No "ML_STAR" section in method editor toolbox

- **Topic URL:** https://labautomation.io/t/no-ml-star-section-in-method-editor-toolbox/4737
- **Topic ID:** 4737
- **Total Posts:** 16

---

## [Question #1] Magnus Madsen (@MagnusReshape)
*Posted: 2024-10-19T16:03:05.654Z*

Hi

We recently purchased a second hand Hamilton Starlet. I installed Venus on a Windows laptop, and have been able to get everything up and running so far. When I do a System Deck layout, and if I go to one of my plates/tip racks and use the “Move probe” command, it succesfully homes the robot, picks up needle and moves to the correct locations etc.

However, when trying to create methods, I simply can not figure out why I don’t have access to the “ML\_STAR” toolbar section mentioned in the manuals and everywhere else. Not having this means I don’t have the “Initialize” step or any others. When I try to use steps from the “Microlab STAR Smart Steps” also visible in the screenshot, it just seems like nothing wants to happen/I can’t get it to actually accept even a single step.

I also often get an “Out of memory” error and can’t find a reference to this anywhere, not sure if anyone knows what causes this?

[![image](images/4737_001_dc212e4beba1ed3a70f158ad98b2c6862b72412b_2_166x500.jpeg)

image286×861 77 KB](images/4737_001_dc212e4beba1ed3a70f158ad98b2c6862b72412b_2_166x500.jpeg "image")

I’d be very happy to pay an hourly rate for someone to help get us through the last bit of config on a video call or remotely. I feel quite confident in being able to build workflows etc once we have the basic setup done and working end to end, but it’s very difficult to troubleshoot, so hoping for help! Thank you

---

## [Reply #2] tarun.chapman (@tarun.chapman)
*Posted: 2024-10-20T00:57:10.259Z*

Hiya, welcome to the forum ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:") for the ML\_STAR toolbar section, would you be able to check something for me - if you open the system configuration editor (found under the tools tab), does it have a tab for Microlab STAR, and if so, what does the “step selection” section within it look like? For the memory error, there are a couple of potential ones. Is it error code **0xa0220001**? If so then you can try to either increase the amount of RAM Venus has been allocated or in task manager, go to details, right click the hamilton software and assign priority high. For that and other error codes, [this site](https://venuslibrarydocumentation.readthedocs.io/en/latest/RuntimeErrors.html#runtimeerrors) has a lot of them listed as well as suggested fixes.

---

## [Reply #3] Magnus Madsen (@MagnusReshape)
*Posted: 2024-10-20T13:25:05.238Z*

In the configuration editor, I only have the “Microlab(?) STAR” tab, see image here. I’ve changed visibility to “step visible” for all commands under step selection tab, but there are simply no “initialize” step for example  
![image](images/4737_001_c3da4998ac90d8357824653778038c30a1c85c34.png)

Thank you for the error code overview! I didn’t see any actual error codes, just a Windows pop-up modal without additional context, but I’ll try the proposed fixes anyway and see if I can locate an error code

---

## [Reply #4] John (@Kastronaut)
*Posted: 2024-10-20T14:57:28.670Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) or [@NickHealy\_Hamilton](/u/nickhealy_hamilton) may be able to assist here.

---

## [Reply #5] tarun.chapman (@tarun.chapman)
*Posted: 2024-10-21T08:08:21.097Z*

Have you also changed the step visibility under the microlab starlet tab? Because those are two different things, one handles general commands and one handles star-specific commands such as initialization

---

## [Reply #6] Magnus Madsen (@MagnusReshape)
*Posted: 2024-10-21T10:17:16.947Z*

Hi Tarun, yes - actually had a brief session with Kastronaut yesterday, but everything was configured as it should and ML\_Star simply isn’t showing up. We tried re-installing Venus with a new version from a separate source, but it didn’t help.

---

## [Reply #7] tarun.chapman (@tarun.chapman)
*Posted: 2024-10-21T10:22:41.141Z*

This might be a silly question but have you run the Hamilton Support Software?

---

## [Reply #8] Magnus Madsen (@MagnusReshape)
*Posted: 2024-10-21T10:57:01.097Z*

This is integrated into the Venus software rihgt? I believe so, but not sure. Is there a specific diagnostic tool or anything I might be able to run?

---

## [Reply #9] John (@Kastronaut)
*Posted: 2024-10-21T12:42:39.287Z*

It might be worth nothing that this STARlet configuration has a 96 head AND 8 channels, right [@MagnusReshape](/u/magnusreshape) ?

---

## [Reply #10] Magnus Madsen (@MagnusReshape)
*Posted: 2024-10-21T12:58:36.890Z*

Yes, 96 head and 8-channel and I believe the “large gripper” gripping device

---

## [Reply #11] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-10-21T13:45:51.056Z*

For the ML\_STAR steps to appear in the toolbox, the method must be linked to a system deck that has the ML\_STAR device added. Try creating a new system deck, and select ML\_STAR as shown below and select OK.

![image](images/4737_001_6123be0a026bc859ebc7e721ea310468f8884746.png)

Save the new system deck and while you have it open, go to File->New->Method and save the new method, give it a name and select Save. This would automatically link the system deck to the method. You should now see the ML\_STAR commands in the toolbox.

You could then go to the System Configuration Editor in the ML\_STAR section to make all or only specific individual commands visible.

[![image](images/4737_002_da6c34af2c9a48294002709d8d4cefdc4af5352b.png)

image874×493 20.4 KB](images/4737_002_da6c34af2c9a48294002709d8d4cefdc4af5352b.png "image")

---

## [Reply #12] Magnus Madsen (@MagnusReshape)
*Posted: 2024-10-23T12:25:02.602Z*

Hi Eric, thank you. I just tried replicating this, but I get the same results.

1. New system deck shows you have in the screenshot (ML\_STAR). Save this
2. Create new method while having the system deck open that just initialized and save this
3. Open system configuration editor and set all steps visible

I still don’t have any “ML\_STAR” toolbox available in my “Steps” toolbox. This is also what I believe I did the first time and tried with the help of Kastronaut - it feels like some kind of bug where the Steps simply don’t show up in the “Toolbox” pane?

---

## [Reply #13] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-10-23T17:10:43.865Z*

Hmm, I’m not sure what’s going on here then - you may have to perform a repair or reinstallation of the software.

---

## [Reply #14] tarun.chapman (@tarun.chapman)
*Posted: 2024-10-25T08:17:20.405Z*

Have you tried right clicking the toolbox, click add/remove instrument, and checking that the box with the “Microlab STAR” is selected, and that low-level steps are on the “visible” mode?

---

## [Reply #15] Magnus Madsen (@MagnusReshape)
*Posted: 2024-10-25T15:09:48.688Z*

Thank you Eric

Tarun - yes, did a lot of rounds back and forth at all levels of add/remove instrument, creating new system deck, linking to new method, enabling all steps, re-installing software etc etc. Only thing I haven’t tried is a completely separate computer. Thank you, I think I might need to try that - do I need a computer connected to the instrument for this to show up? If you know? I have a desktop in another location I could try installing Venus on and see if it works

---

## [Reply #16] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-10-25T15:51:06.571Z*

No, you don’t need to be connected for the ML\_STAR commands to show up. If you have another computer to install VENUS and see if it works, that would help isolate the issue.

---
