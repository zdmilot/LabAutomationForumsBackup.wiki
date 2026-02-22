# TADM out of tolerance despite TADM being off

- **Topic URL:** https://labautomation.io/t/tadm-out-of-tolerance-despite-tadm-being-off/2000
- **Topic ID:** 2000
- **Total Posts:** 15

---

## [Question #1] Hans-Otto (@yunghans)
*Posted: 2023-08-15T14:29:37.390Z*

Hey all,

I exported a method (method 1) developed on star A, imported it on star B (did not replace the existing library files and so on). The Venus’ versions on the robots are different, but everything worked fine (method 1) in both simulation and real run (transferring serum and methanol).

Star A works fine (all methods) and has no problems when importing methods from different different Venus versions whatsoever.

However, star B has now started to throw a specific error when running on our main routine method (NOT method 1): TADM bands out of tolerance - even though TADM is turned off for this particular step.

Concrete step: wet tips with 500uL of 9:1 acetonitrile:methanol, then aspirate 400 uL of the same solution, jet dispense and repeat for whole sequence. The error occurs when wetting/aspirating.  
Note: high humidity (60%), but the method works on star A which is exposed to the same humidity levels.

Any ideas?

Thanks in advance!

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-08-15T17:34:02.435Z*

It sounds like you have TADM set to recording mode on one install, and monitoring mode on the other. That error can only be triggered when using a TADM enabled liquid class with TADM mode set to monitoring (which is a global setting defined in system configuration editor).

This error occurs when the live pressure value reported by the pipette heads internal pressure sensor exceeds or undershoots defined upper and lower pressure guard bands for the aspiration or dispense. This also occurs if guard bands are not defined in the liquid class, at the volume being used for aspiration and/or dispense. Again, these errors only occur when TADM mode is set to ‘monitoring’.

More detail regarding this topic is discussed in the following post:  
<https://forums.pylabrobot.org/t/detecting-a-clog/1237/2?u=nickhealy_hamilton>

Is the intent to have TADM set to monitoring? If this was set by mistake, simply change to ‘recording’ mode.

[![image](images/2000_001_24f36027d84b4f052a6480946651033f6bc67ed2_2_519x500.png)

image931×896 172 KB](images/2000_001_24f36027d84b4f052a6480946651033f6bc67ed2_2_519x500.png "image")

Thanks.

-Nick

---

## [Reply #3] Hans-Otto (@yunghans)
*Posted: 2023-08-15T18:29:52.274Z*

Hey Nick, thanks again for the quick reply!

![](images/2000_001_48.png) NickHealy\_Hamilton:

> Is the intent to have TADM set to monitoring? If this was set by mistake, simply change to ‘recording’ mode.

The intent is to have TADM set to monitoring.  
But not for this liquid (acetonitrile) (as far as I can see in the method delivered by Hamilton). What I mean is that for acetonitrile we (aka the delivered method by Hamilton) do not have recorded any bands and did not enable this feature when using the standard liquid class (acetonitrile) in our method.

Again: this error does not occur with serum (TADM on) but with acetonitrile (TADM off).

[![IMG_6477](images/2000_002_eb496b4ea87fcf4a3ebabdf8e1af99bd44419020_2_375x500.jpeg)

IMG\_64771576×2100 795 KB](images/2000_002_eb496b4ea87fcf4a3ebabdf8e1af99bd44419020_2_375x500.jpeg "IMG_6477")

  

[![IMG_6491](images/2000_003_dd9e46545873db4178adf9da81aedab003a95da7_2_554x500.jpeg)

IMG\_64911915×1727 614 KB](images/2000_003_dd9e46545873db4178adf9da81aedab003a95da7_2_554x500.jpeg "IMG_6491")

Is it now right to assume that the error might occur due to physical parameters (“bad”/too different acetonitrile/MeOH solution, humidity) and because I imported a method from another robot (and might have messed up some library hidden some where deep)?

The method has been working fine for a long time, even after I imported methods from the other robot. But two days in a row might indicate a more serious problem which should be solved.  
If you think I should reach out to Hamilton Nordics for help, let me know! I will first run som tests and see.

I hope it has something to do with the solution and not with the system. I will conduct some more tests tomorrow and let you and the community know if the error disappears by itself :):):)![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #4] Hans-Otto (@yunghans)
*Posted: 2023-08-16T08:57:11.400Z*

[@NickHealy\_Hamilton](/u/nickhealy_hamilton)

First I was working on another, new method in the method editor. I work in a hospital, plus I don’t want to mess up the delivered Hamilton method, so I decided to save this new method in a “safe” and extern (not C) directory (not sure about all the specifics and setup of this directory).

Then I was about to test the Hamilton routine method, but suddenly I received an SQL database error.  
This has not happened to me before and I could not see how I provoked this error, so I restarted the pc and robot.

After that I tested the delivered Hamilton routine method and everything worked fine, despite same humidity and temperature levels as the two previous days! (star b)

So I was wondering if one should always create/edit new methods in the local C drive in order to be safe?

---

## [Reply #5] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-08-16T13:25:51.337Z*

I **strongly recommend** keeping all method dependent Hamilton files (method, libraries, labware, custom dependencies) within the HAMILTON folder. Once dependent files start getting saved to non-standard drive locations (especially networked drives only your organization has access to), things can get quite messy in terms of organization, external support and export/import to other PCs/systems.

Additionally, if all installation and method-related files are within the same folder, it is much easier to backup everything needed to run a production system, or restore from backup in the case of a reinstallation or software upgrade. If files are all over the place, it can be especially hard to ensure everything was restored.

You can only impact the functionality of another method by modifying one of its dependent files (or the method itself). In most cases, this would be a custom library (SMT), labware definition, or shared deck layout file (if applicable). If you need to make modifications to a file that has not been localized to a single method and may be shared, then make a new copy and use that file for development.

In the case that something does get overwritten, then you can always restore from a backup PKG.

The SQL server error encountered when starting the run is not related to the generation of new Hamilton files outside of the C drive. If it happens again, more detail regarding the context of the error would be needed as there are numerous types of SQL server connection errors that have different causes.

Thanks.

-Nick

---

## [Reply #6] Hans-Otto (@yunghans)
*Posted: 2023-08-16T13:41:55.721Z*

Thanks a lot!  
I will do as you say.![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #7] Evan (@evwolfson)
*Posted: 2023-08-16T17:38:15.560Z*

Relevant story:  
<https://forums.pylabrobot.org/t/fixing-labware-file-dependencies/1585/5?u=evwolfson>

---

## [Reply #8] Hans-Otto (@yunghans)
*Posted: 2023-08-16T20:25:16.770Z*

Hahaha! ![:joy:](https://labautomation.io/images/emoji/twitter/joy.png?v=12 ":joy:")

---

## [Reply #9] Hans-Otto (@yunghans)
*Posted: 2023-08-17T10:46:39.836Z*

[@NickHealy\_Hamilton](/u/nickhealy_hamilton)  
Some more info:  
After being in contact with our local Hamilton folks we have found out that one of the runs did not execute properly (I probably aborted the run after seeing some error or closed the run control before receiving an “End method.”).

This lead to the anti-droplet-control (which I used in the new method which I was developing) not turning off properly.  
This again then probably affected the TADM settings in our main routine method and resulted in an error.

Restarting the pc (and robot) leads to everything working fine again.

---

## [Reply #10] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-08-17T13:05:36.162Z*

Your follow-up is greatly appreciated! Thank you for the further clarification. Glad to hear everything is good now!

---

## [Reply #11] Hans-Otto (@yunghans)
*Posted: 2026-01-14T14:05:12.012Z*

Just a quick follow up question.

Is this the right use of Anti-Droplet-Control (ADC), and will this NOT interfere with TADM?:  

[![image](images/2000_001_5aadd3e90a8c4b7f080b2f288be6914477e18313_2_690x482.png)

image1714×1199 206 KB](images/2000_001_5aadd3e90a8c4b7f080b2f288be6914477e18313_2_690x482.png "image")

---

## [Reply #12] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2026-01-14T14:56:09.964Z*

Hi [@yunghans](/u/yunghans) ,

In your example, I would recommend turning on ADC after the aspirate since the tip will be fresh at the time of the first aspiration. There will be no necessity for monitoring at that time.

No ADC should not affect TADM. ADC monitoring is turned off during aspiration and dispense steps.

---

## [Reply #13] Hans-Otto (@yunghans)
*Posted: 2026-01-14T19:15:54.176Z*

Thank you for the quick reply!

I don’t fully understand why I should turn on ADC After aspiration.

The figure shows that if I turn on ADC before aspiration it will prevent Drops between aspiration and dispense - which I want.  
And turning it off After dispense will Turn it off After tip eject (?).

But if I understand the figure Right turning on ADC Afters Aspiration will only prevent Drops After dispense and tip eject to waste - or did I misundersrands?

Isn’t tip eject «other action»?

Appreciate and Looking fortward to your reasoning!

Greetings from Oslo!

---

## [Reply #14] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2026-01-14T20:37:30.135Z*

Hi [@yunghans](/u/yunghans) ,

Apologies. I had to consult the sacred texts for clarification. How the enabling and disabling works is it sets a background parameter to either off or on. This inherently doesn’t change the monitoring mode at the time the command is called but will turn it on/off on the next Aspiration/Dispense step only.

So, the order of operation would be to turn it on before your first aspiration like you have and then you turn it off **BEFORE** the last action you want to monitor for drops. Typically, this would be the dispense. Below is an example:

[![image](images/2000_001_a765e2833972c67eacc08911faef6ed63a6320f2.png)

image659×262 89.7 KB](images/2000_001_a765e2833972c67eacc08911faef6ed63a6320f2.png "image")

Even though the off command is called before the dispense, it won’t actually stop monitoring until after the dispense has finished.

Setting it up in this way makes sure that ADC does not carry over to the next pipetting loop when it isn’t expected.

---

## [Reply #15] Hans-Otto (@yunghans)
*Posted: 2026-01-14T21:57:22.544Z*

Amazing - Thank you so much for the clarification! ![:star_struck:](https://labautomation.io/images/emoji/twitter/star_struck.png?v=14 ":star_struck:")![:blush:](https://labautomation.io/images/emoji/twitter/blush.png?v=14 ":blush:")

---
