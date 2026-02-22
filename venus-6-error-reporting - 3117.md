# Venus 6 Error Reporting

- **Topic URL:** https://labautomation.io/t/venus-6-error-reporting/3117
- **Topic ID:** 3117
- **Total Posts:** 18

---

## [Question #1] Bradley Bare (@BirdBare)
*Posted: 2024-03-05T17:49:55.568Z*

Hello,

I wanted to create this thread so we can collectively report errors with Venus 6.

I’ll start:

- ISwap place command: Advanced dialog is now missing so I cannot enable / disable collision control
- Track gripper: Taught locations no longer request the correct access region. This can cause collisions in the pipetting deck because the pipetting gantry will not move out of the way.
- Tip roll off on eject: Setting does not seem to do anything. I cannot get the tip roll off to work at this time.

---

## [Reply #2] Bradley Bare (@BirdBare)
*Posted: 2024-03-05T22:54:13.570Z*

The plot thickens. I CANNOT use the iSwap currently. See error below:

[@DanHartman\_Hamilton](/u/danhartman_hamilton) [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) [@BrandonBare\_Hamilton](/u/brandonbare_hamilton)

```
2024-03-05 16:47:21> Microlab® STAR : iSWAP Get Plate (Single Step) - start;
2024-03-05 16:47:21> Microlab® STAR : Main - error; An error occurred while running Vector.  The error description is: Negative value received but positive value expected.   (-1  found in key Instrument::collisionControl) (0x28 - 0x2 - 0x808) 
2024-03-05 16:47:21> Microlab® STAR : iSWAP Get Plate (Single Step) - complete with error; An error occurred while running Vector.  The error description is: Negative value received but positive value expected.   (-1  found in key Instrument::collisionControl) (0x28 - 0x2 - 0x808)   > :
```

See image below where “Advanced” is missing…

![image](images/3117_001_f1760dab7bd2ac9941c5a52a5187593ea29da179.png)

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-03-06T00:36:51.581Z*

The Advanced section would only have the “enable / disable collision control” function, but this option has no effect in VANTAGE 6.0. It´s intended only for the pipetting arms in dual arm systems, not for the gripper itself. In version 6.2, this Advanced option will be included to allow disabling of the iPG collision control instead of the dual arms.

As for the errors you’re getting, something else must be going on with your setup as I see STAR in the trace, but I presume this is for a VANTAGE. Please provide more context - VENUS 6 version, what instrument you’re working on, what installer was run (there are separate VENUS 6 installers for VANTAGE and STAR), and if this was a clean install or was installed on top of an existing VENUS setup.

Troubleshooting install issues over a forum is not ideal though so it may be prudent to have local apps assist.

---

## [Reply #4] Alvaro (@AlvaroCuevas_Hamilton)
*Posted: 2024-03-06T13:48:49.312Z*

Hi [@BirdBare](/u/birdbare),  
I agree with Eric, I´d double check that you haven´t installed anything on top of the VANTAGE install.

**Missing ‘advanced’ Place Plate dialog**  
I assume that you are working with a method written in a previous VENUS version. In the Method Editor try to open the existing Plate Place step, click OK to close the dialog, then save your method. That should re-write the code for that step.

**Track gripper collision control with taught paths**  
This has been fixed in the upcoming 6.2 release in May/June. In the meantime, use the Move to Position command to manually move the pip arm away if needed.  
![image](images/3117_001_2222b492cfcbcc2f156847d205ddae73373d9173.png)

**Tip roll off on eject**  
Can you give us more details about your system configuration and what waste you are trying to do the tip roll off on? (a screenshot of the decklayout would be perfect)

---

## [Reply #5] Bradley Bare (@BirdBare)
*Posted: 2024-03-06T15:14:53.544Z*

Thank you!

This was a “clean” install on a new PC. An application specialist came onsite to perform the installation. I say clean because there were quite a few issues with the DB creation that required a full uninstall and reinstall. I was not aware of 2 installers for Venus 6 but I presume I have the Vantage version.

VENUS for VANTAGE - 6.0.2.3426  
INSTINCTV-Hamilton-V2.3.00022.09502  
Vantage instrument.

[@AlvaroCuevas\_Hamilton](/u/alvarocuevas_hamilton) is correct. I was working with a previous Venus method and as such that caused the error. I updated the steps as he suggested and the error went away.

Great to know the track gripper has been fixed in an upcoming release!

As far as tip roll off: I have a vantage with a universal waste in module position 2. I have the system configuration to roll off right but no roll off is occurring.

---

## [Reply #6] Alvaro (@AlvaroCuevas_Hamilton)
*Posted: 2024-03-06T16:24:51.738Z*

Try re-snapping the universal waste in your deck layout:

1. Open the deck layout
2. Click to select the waste
3. Drag it until you see the 4 arrows indicating a correct snap into position  
   ![image](images/3117_001_3bebd9d90c3eb622ba9ef5c40d0c97920acc2811.png)

The universal waste snap sites have been updated in VENUS 6 and you probably need a minor adjustment. If it´s not matching the X position, due to a bug it will disable the tip roll off (this has also been fixed for the next release)

---

## [Reply #7] Bradley Bare (@BirdBare)
*Posted: 2024-03-06T16:43:37.687Z*

Amazing! I will try this

Edit: Fixed it!

---

## [Reply #8] Bradley Bare (@BirdBare)
*Posted: 2024-03-07T19:09:29.399Z*

Hi,

A few annoying bugs I believe:

- The entry exit initialization requires that the pipetting gantry is not above it. I had to add a MoveToPosition step to move to waste so it was out of the way. Is it possible to move the gantry to waste after ML\_STAR initialization (or all initialization) so it is not directly above the EE? It would be nice to also move it to waste upon end method if that is possible as well.
- The labware position training is VERY slow after clicking OK (the cleanup portion). Can the commands be executed quicker?

---

## [Reply #9] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-03-07T21:39:10.147Z*

For the EE initialization, yes you can add one MoveToPosition command after the initialization. This has been addressed in an upcoming version. It’s good practice to include the MoveToPosition command at the end of the method and in the OnAbort tab.

For the labware position training, from our testing, it seems to be ~5 seconds. If it is excessive, please provide a comm trace so we can investigate.

---

## [Reply #10] Kalpesh Gupta (@Kalpesh)
*Posted: 2024-03-07T23:09:26.819Z*

Hello Brady,

This is great. [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) should we post here for venus 6 on star also or make a separate one for star?

---

## [Reply #11] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-03-08T15:03:26.508Z*

You can post them here. It would be helpful if VENUS version number, platform, and OS were provided at a minimum. Trace and com trace files also would help.

Please know that many items have been addressed in the forthcoming 6.2 (estimated for June release). As soon as it is available, I will update the forum and provide the release notes.

---

## [Reply #12] Dominik Buchner (@dominik.b)
*Posted: 2024-03-08T15:19:43.527Z*

Hi Alvaro,  
I’m facing the same issue, however resnapping does not fix it. The tip waste position is about 10 mm off to the right.  
I have had my VENUS updated to 6.0.2.50007 today. Any recommendations?

---

## [Reply #13] Bradley Bare (@BirdBare)
*Posted: 2024-03-08T15:42:19.994Z*

It definitely worked for me. Are you snapping the waste bar?

Green part.

![image](images/3117_001_3fe799e930ba8beee81d5607794b16a80926e125.png)

---

## [Reply #14] Alvaro (@AlvaroCuevas_Hamilton)
*Posted: 2024-03-08T15:52:17.409Z*

1. Check your instrument setup in the System Configuration Editor. In what slot is your Universal Waste defined? Is this a 2.0 or 1.3m system?
2. Open your layout in the method editor and resnap the waste. Then right click on the waste bar > adjust location and post a screenshot of the X coordinate.

---

## [Reply #15] Dominik Buchner (@dominik.b)
*Posted: 2024-03-08T17:31:16.261Z*

Hi Alvaro,  
I’ll try this on monday. Waste slot is on position 3 in a 2m system. However, I only snapped the universal waste, did not know that I have to snap the waste bar in addition…

---

## [Reply #16] Dominik Buchner (@dominik.b)
*Posted: 2024-03-11T06:31:06.734Z*

Got it to work, I was just to stupid to move the waste tray to the correct spot -.-. Other than that I like the new design of VENUS 6 especially the shortcuts to anything. Will make my job explaining stuff to my lab much much easier ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #17] Dominik Buchner (@dominik.b)
*Posted: 2024-03-11T15:40:43.062Z*

Okay, I got almost everything fixed but one error, and I’m sure I cannot be the only one: In the new run control my deck layouts are bricked and I did not find a way to fix it

Legacy run control:  

[![image](images/3117_001_c854d83153f70738ffc65e688886f9b977950047_2_690x283.png)

image1164×479 71.5 KB](images/3117_001_c854d83153f70738ffc65e688886f9b977950047_2_690x283.png "image")

Same deck layout in the new run control:  

[![image](images/3117_002_e9e2ae36e5bca8d449722ed331ded0169625ab62_2_690x312.png)

image917×415 85 KB](images/3117_002_e9e2ae36e5bca8d449722ed331ded0169625ab62_2_690x312.png "image")

If I recreate the deck layout with VENUS 6 they look fine, I just don’t want to recreate N deck layouts with k sequences. Please tell me there is an easy fix for this ![:pray:](https://labautomation.io/images/emoji/twitter/pray.png?v=12 ":pray:")

€dit: Maybe as an update: The new run control seems to not show anything that does not have a .x connection, which is not optimal, since there is not a .x definition for everything. Concerning the MPE, at least the positioning seems to be fine after removing it and putting it back on the deck.

---

## [Reply #18] Alvaro (@AlvaroCuevas_Hamilton)
*Posted: 2024-03-13T19:54:56.665Z*

Hi Dominik,  
I´ve sent you a DM with instructions to send me the files for investigation. Thanks!

---
