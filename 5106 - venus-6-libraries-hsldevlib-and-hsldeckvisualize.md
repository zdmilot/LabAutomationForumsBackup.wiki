# Venus 6 Libraries. HSLDevLib and HSLDeckVisualize

- **Topic URL:** https://labautomation.io/t/venus-6-libraries-hsldevlib-and-hsldeckvisualize/5106
- **Topic ID:** 5106
- **Total Posts:** 18

---

## [Question #1] Kalpesh Gupta (@Kalpesh)
*Posted: 2024-11-19T17:13:29.688Z*

Does anyone know any solution to this?

We are interested in potentially switching to the new Standard Run Control from Legacy Run Control on venus 6, however we are having issues with two Hamilton Libraries. HSLDevLib and HSLDeckVisualize.

Objects created with the Dev library do not appear on the deck in Standard Run Control.

Objects that have been instructed to flash/appear with the Deck library do not appear.

Additionally, we do not even see sequence positions register as used when pipetting occurs in Standard Run Control with our methods.

Is this the expected behavior of these libraries in Standard Run Control? Are there updated versions of these libraries? Are there alternative libraries?

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-11-19T21:16:41.907Z*

Hi Kalpesh,

The Dev library functions to add/remove labware during runtime works, but the graphics aren’t updated in the new UI system view. The issue is limited to the visuals.

For the deck visualize library, this issue has been reported and is being addressed in VENUS 6.3.

As these are default libraries, there aren’t alternatives that I am aware of and any updates would coincide with updated versions of VENUS.

Thanks,

Eric

---

## [Reply #3] colin wehrhan (@cwehrhan)
*Posted: 2024-11-20T19:19:46.387Z*

Hi Eric,

Any idea on when 6.3 will be available? The labware not showing with deck visualize is the main reason we haven’t been fully upgrading to Venus 6. Glad to hear you are working on it!

Thanks,  
Colin

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-11-20T19:56:06.953Z*

Estimated by the end of Q1, 2025. We have an early build we’re starting to test with so I am hopeful we’ll be able to meet that estimate.

---

## [Reply #5] Paul Gabriel (@Paul.Gabriel)
*Posted: 2025-05-19T19:56:52.962Z*

![](images/5106_001_1720_2.png) EricSindelar\_Hamilton:

> are default libraries, there aren’t alternatives that I am aware of and any updates would coincide with updated versions of VENU

Any updates on the release date of Venus 6.3? I’d like to use the deck visualize library but am experiencing the same issues as OP in my current Venus version.

---

## [Reply #6] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-05-19T20:22:59.193Z*

I’ve been told June timeframe. When it is released, I’ll be sure to post the news and revision history on the forum.

---

## [Reply #7] colin wehrhan (@cwehrhan)
*Posted: 2025-09-08T23:28:14.627Z*

Hey [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton),

Any update on this, this is blocking us from moving to Venus 6, which is becoming a problem with Venus 6 being the only windows 11 validated software.

---

## [Reply #8] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-09-09T18:34:16.736Z*

![](images/5106_001_3293_2.png) cwehrhan:

> deck visualize is the main reason we haven’t been fully upgrading to Ven

I received another beta build candidate yesterday so hopefully it should be soon so long as no new issues come up.

---

## [Reply #9] colin wehrhan (@cwehrhan)
*Posted: 2025-09-09T18:51:21.470Z*

Is there a quick hack we can do to get deck visualize working? Or is it a complex process?

I’m guessing that somehow the new run control deck is not getting updated by dev lib since there’s a big disclaimer on devlib functions “Manipulations to the deck layout from HSL are not written to the deck layout definition file.”

---

## [Reply #10] colin wehrhan (@cwehrhan)
*Posted: 2025-09-09T19:12:59.638Z*

Trying to run old run control on our Venus6 machine seems to break any supplemental libraries that use a .dll during install, ie “class not registered”. So for Venus6 it looks like we need to use new run control.

Quite the pickle!

---

## [Reply #11] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-09-09T19:55:11.895Z*

The class not registered error shouldn’t be specific to the run control that is used so it sounds like something else may be going on with your setup. If you’d like to send me a direct message with pertinent files (traces, method, etc.) and details, we can look into it!

---

## [Reply #12] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-09-09T20:04:29.082Z*

As for a quick hack, I checked with the internal teams and there’s no manual workaround/manual file copy for the issue. It’s related to the new instrument viewer component, not the HSLDeckVis library.

---

## [Reply #13] colin wehrhan (@cwehrhan)
*Posted: 2025-09-10T16:03:24.124Z*

Let me get back to you on the class unregistered. It’s the JSON library, need to isolate it and do some testing.

It’s odd it works when running Venus6 run control but when running in “old” run control on the same computer it throws class unregistered.

I think it’s installing in the wrong folder but I don’t understand how it’s working for one but not the other

---

## [Reply #14] Kalpesh Gupta (@Kalpesh)
*Posted: 2025-09-10T16:17:30.084Z*

[@cwehrhan](/u/cwehrhan) : Just to confirm, there is a new JSON library for Venus 6. Are u using that? Also in past for Json and some other libraries, u need to uninstall the old one and then install the new one. Not sure if that is the problembut just want to let u know

---

## [Reply #15] Nick Healy (@NickHealy_Hamilton)
*Posted: 2025-09-10T16:21:35.082Z*

HI [@cwehrhan](/u/cwehrhan)

[@Kalpesh](/u/kalpesh) beat me to it - he is correct that VENUS 6 requires a new version of the HSLJson library to be compatible with some updated software components that also use JSON parsing. And yes, you will need to uninstall the existing library prior to installing this one.

Updated installer here:

![](images/5106_001_7a001b4c2d7272ed7ed81d03ccfaefa3d8a92e90.png)
[Hamilton](https://download.hamiltonsupport.com/wl/?id=vBtXgHqwGjjLLVzXmtPaxyzkIREcPhAX)

### [HSLJson Library v2.0.1 Installer.zip](https://download.hamiltonsupport.com/wl/?id=vBtXgHqwGjjLLVzXmtPaxyzkIREcPhAX)

Thanks.

-Nick

---

## [Reply #16] colin wehrhan (@cwehrhan)
*Posted: 2025-09-10T17:18:25.080Z*

No way! Thanks everyone! Any other libraries we should be watching out for?

---

## [Reply #17] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-09-10T17:21:53.800Z*

Just the others mentioned in this post: [New VENUS Software Release - #41 by EricSindelar\_Hamilton](https://labautomation.io/t/new-venus-software-release/1737/41)

---

## [Reply #18] Kalpesh Gupta (@Kalpesh)
*Posted: 2025-09-17T20:29:12.753Z*

there around 6-7 libraries depending on what u have with venus 6

---
