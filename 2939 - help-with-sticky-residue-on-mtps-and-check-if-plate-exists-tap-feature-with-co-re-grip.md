# Help with sticky residue on MTPs and "Check if Plate exists" tap feature with CO-RE Grip

- **Topic URL:** https://labautomation.io/t/help-with-sticky-residue-on-mtps-and-check-if-plate-exists-tap-feature-with-co-re-grip/2939
- **Topic ID:** 2939
- **Total Posts:** 14

---

## [Question #1] Mark Byrne (@mnb18)
*Posted: 2024-02-09T21:43:33.735Z*

Good afternoon everyone,

I just joined the community today but I have been reading through all of the forums and can not thank everyone enough for all of the amazing help!

We have an issue on our STARs that I am hoping there is a solution for. Our methods use the CO-RE grippers to move our MTPs from location to location around the deck. To confirm successful movements we implement a plate tap with the CO-RE paddles. Some of the MTPs have been previously sealed with an adhesive film for either cold storage or PCR. The seal material used claims that no residue will be left behind when peeled, but in my experience this is not the case. There have been multiple instances of the CO-RE paddles sticking to residue left over from seal material which caused the MTP plate to flip over off the carrier. As far as I know, successful movement with the CO-RE paddles requires a “plate tap” to check for the plate presence.

To mitigate risk to the MTP, the “Plate Tap” has been removed on certain plates that may have seal residue on them, but in turn we have lost the ability to know if movements were successful. This leads to transfers to the MTPs destination position but the plate was never moved successfully from its source( ie tabbed carriers were gripping the MTP with enough force where the CO-RE paddles couldn’t pick it up).

Is there a way, with the CO-RE paddles, to confirm if a plate movement was successful without the tap feature? Any guidance on this issue is so greatly appreciated. Thank you so much everyone and have a wonderful weekend!

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-02-12T17:40:52.740Z*

Hi Mark, and welcome to the forum!

While there may be a couple options that can help here, I’d like to preface the post by stating that it sounds like your observed CO-RE grip ‘Get Plate’ and ‘Place Plate’ step performance is less robust than typical, and could be subject to some optimization in order to prevent transport issues entirely. Dropped plates should be extremely atypical.

For starters, I’d double check that your labware definitions are accurate and true to the plate, and also ensure that the taught deck coordinates for your plate positions are representative. You’ll also want to ensure that your grip parameters are optimal. I typically recommend using as accurate a grip width as possible relative to the grip height used, and apply 50% force. For typical MTP style plates, 3mm grip height is good and what I almost always use. Additionally, I like to slow down the Z speed during placement just a bit (relative to default 128.7mms) to around 80mm/s, and use a 1mm press down distance, which provides an additional downwards ‘shove-like’ movement at the end of placement into the locator.

![image](images/2939_001_72c21914139de688fbc3d95a310251cea7e5e402.png)

> tabbed carriers were gripping the MTP with enough force where the CO-RE paddles couldn’t pick it up

This also strikes me as abnormal. Would you mind providing a bit more detail here regarding the style of carriers? This should not be an issue under normal circumstances.

While the ‘Check if plate exists’ feature is certainly useful, I would not qualify it as a requirement for robust CO-RE grip steps

That all said, there are other options to get the channels to interact with a plate after placement has occurred. You’ll see numerous mentions of the [STAR Tools](https://download.hamiltonsupport.com/wl/?id=XoCJWguPY7b9izjKUO524jQ2iRIu7Hbd) suite all over the VENUS section of the forum, which includes a Channel Tools library that features numerous useful custom channel functionality. In your case, there are two functions that may be of interest to you:

[![image](images/2939_002_7971e856a8d6a1f875077fb86310b6d47ab7e0cf_2_690x448.png)

image1852×1203 259 KB](images/2939_002_7971e856a8d6a1f875077fb86310b6d47ab7e0cf_2_690x448.png "image")

Note that neither of these will be particularly helpful if there isn’t a region of the plate that doesn’t have significant adhesive on it.

**STAR Channel Tools::MOVE\_CheckPlateWithTwoChannels**

This is the most similar to the 'Check if plate exists, but allows for some customization. If there are regions of the plate less prone to adhesive residue after peeling, then you can customize the ‘tap width’ to whatever you want (relative to plate center). Additionally, you have the option to have the two channels that will perform the tap to pick up tips prior to the function. This will significantly decrease contact area relative to two CO-RE paddles.

**STAR Channel Tools::PLATE\_STACK\_CountPlateStacks**

This function will use a channel (no tip or CO-RE tool required to be loaded) to ‘probe’ a stack of labware and return a count of stacked labware present at the site(s). This works by sending a channel down gently in Z until it makes contact with labware dead-center. While this was intended primarily to confirm labware counts loaded in stacks, it also works with ‘stacks of one’ with unstacked labware. If no labware is present at the sequence site, then the function will yield a count of 0.

Hope this helps!

-Nick

---

## [Reply #3] max (@max)
*Posted: 2024-02-14T05:28:17.316Z*

In my experience, the check if plate exists functionality fulfills two tasks:

- check if plate exists (obviously)
- pull down slightly elevated placed plates

That said, to overcome the mentioned issues with the grippers tapping the plate, you could also think about reserving one tip per run for that task. You could pick up the tip to sense at a desired coordinate (e.g. a corner which is not sticky) if there exists a physical object with the expected z-value and then place the tip back in the tip rack for re-use.

However, that was just a rude workaround and I second Nick’s recommendations to optimize the plate transports in first instance.

[@NickHealy\_Hamilton](/u/nickhealy_hamilton), may I comment that it might by risky in a long term to touch plates covered by known sticky residues directly with the pure channels? I would rather not recommend that.

Cheers  
Max

---

## [Reply #4] Claire Greenwood (@ClaireGreenwood)
*Posted: 2024-02-14T11:09:04.207Z*

Another option would be a vision-based system to confirm the plate is in the correct deck position rather than touching it with the CO-RE grips - sounds like a good use case for LabEye or similar! ([@Shaik](/u/shaik) would be the person to contact for LabEye)

---

## [Reply #5] Shai Kaplan (@Shaik)
*Posted: 2024-02-14T13:37:38.014Z*

Hi Mark,  
If you like to learn how LabEye can solve this for you feel free to contact me via email [shaik@robiotec.com](mailto:shaik@robiotec.com) and I can give you a quick demo.  
LabEye can visually detect many aspects of the liquid handler deck and allow you to solve problems and achieve workflow robustness.  
Shai

---

## [Reply #6] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-02-14T16:27:15.659Z*

Hi Max,

> may I comment that it might by risky in a long term to touch plates covered by known sticky residues directly with the pure channels? I would rather not recommend that.

Absolutely - I would only have the stop disc make contact with fresh or otherwise unsoiled labware surfaces. I should have further elaborated in the post that the plate stack count function will also work with a tip loaded on the channel which will probe the stack/plate center. This is likely ideal in this particular case.

Thanks!

-Nick

---

## [Reply #7] Mark Byrne (@mnb18)
*Posted: 2024-02-14T16:44:13.630Z*

Thank you so much for all of the amazing suggestions, I have some things i need to test out, I am so excited! In an ideal state implementing Labeye and switching to heat sealed plates will cover all the bases. I will be testing these suggestions today and share my findings! I can not thank everyone here enough for the help!

---

## [Reply #8] Kees (@Kees)
*Posted: 2024-05-10T11:16:40.492Z*

Hi [@NickHealy\_Hamilton](/u/nickhealy_hamilton),

Is it also possible to modify the maximum channel press force (motor stop limit) for the check plate step?

Kind regards

---

## [Reply #9] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-05-10T15:34:26.451Z*

Hi [@Kees](/u/kees)

Could you please elaborate on the intent or the underlying issue?

Increasing this value can be harmful to the channel Z drive and is not a solution I would advise.

Lets see if there are other solutions. Thanks.

-Nick

---

## [Reply #10] Manuel (@Manuel)
*Posted: 2025-10-27T13:14:29.961Z*

Hi [@NickHealy\_Hamilton](/u/nickhealy_hamilton)

Is it possible to eject the gripper tools after the “Check if plate exists == False”?  
In the ErrorHandling of the “CO-RE Grip Get Plate Command” I can only find the Error “Labware not Found” but non of the Recovery Options offer a “Eject Tool”.

In my workflow i first want to check if the plate exists, if not i want to eject the tools and abort the run.  
But what happens is that the gripper tools are kept and ejected with the initialization of the next run.

-Manuel

---

## [Reply #11] Nick Healy (@NickHealy_Hamilton)
*Posted: 2025-10-27T14:07:47.565Z*

Hi [@Manuel](/u/manuel),

I would use a set of custom error handling braces to encapsulate your CORE grip movements, using a custom handler section to execute desired actions after CORE grip movements that result in ‘labware not found’ errors.

Ensure to modify the error settings of your step in question to ‘Cancel’ recovery in the instance of a ‘labware not found error’. When ‘Cancel’ is used within error handling blocks, it will cancel current execution flow and jump to the beginning of your custom error handler section.

[![image](images/2939_001_c23b782298e5381fedea66748c09bd77a478df52_2_690x332.png)

image1182×569 51.2 KB](images/2939_001_c23b782298e5381fedea66748c09bd77a478df52_2_690x332.png "image")

An example for your specific request would look as below in method editor:

[![image](images/2939_002_e32d979905df402d980516162a126c86ca455222.png)

image833×266 20.5 KB](images/2939_002_e32d979905df402d980516162a126c86ca455222.png "image")

Forcing an Abort though might be harsh. You could also throw a custom dialog to give the user a chance to load the labware and then retry:

[![image](images/2939_003_12712ada635deaee52c3556012b962650f41538a_2_690x223.png)

image1618×525 94.1 KB](images/2939_003_12712ada635deaee52c3556012b962650f41538a_2_690x223.png "image")

Hope this helps. Thanks.

-Nick

---

## [Reply #12] Manuel (@Manuel)
*Posted: 2025-10-27T14:22:51.674Z*

[@NickHealy\_Hamilton](/u/nickhealy_hamilton)

Thanks. I will try the Channel Tip Eject Command. Wasnt sure if i can use it to eject the gripper tools. I remember reading in a post not to use this command to eject the gripper tools.

-Manuel

---

## [Reply #13] Nick Healy (@NickHealy_Hamilton)
*Posted: 2025-10-27T14:45:50.157Z*

Hi [@Manuel](/u/manuel)

No problem.

Parking the grips with a ‘tip eject’ single step supplemented with an accurate channel pattern is fine. Loading the grips with a ‘tip pickup’ single step causes issues with 1mL CORE paddle transport gold steps. I believe it produces a false ‘position parameter out of range’ error in such cases.

Thanks.

-Nick

---

## [Reply #14] Patrick (@PatrickM)
*Posted: 2025-10-27T19:58:39.786Z*

You can use a tip eject for the paddles because in the guts of Venus, the paddles are just another type of tip. However, because of this you can see fu ky results if things go wrong. If you try to eject the paddles as tips and you run into an error, they will be trested as tips for error handling and you may end up having to fish them out of your waste.

However, Nick’s method is the most straightforward and elegant way to perform your particular errorhandling. The only other which would be more in keeping with the way steps work would be to set up errorhandling by the user with a fake transport above the plate position (with an increased gripping height to avoid actually touching anything), ending in a regular tool eject.

---
