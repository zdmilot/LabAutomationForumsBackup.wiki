# 'Catastrophic' tip pickup errors/trace error question

- **Topic URL:** https://labautomation.io/t/catastrophic-tip-pickup-errors-trace-error-question/6099
- **Topic ID:** 6099
- **Total Posts:** 14

---

## [Question #1] labrat (@labrat)
*Posted: 2025-05-27T18:28:49.820Z*

Hi folks, I’ve got a two-part question:

1. Across multiple STARlets, we’re seeing tip pickup/alignment issues—I’ve played with the tip racks and carriers a bit, and it seems like the tip rack frame (CO-RE II) isn’t clipping fully into some of our newer tip carriers, not even with extra pressure applied. There’s also been a few instances of fully seated tip racks and fully loaded tip carriers being multiple mm off-center when attempting to pick up tips, unsure if the two are related. All that said, the non-clipping tip rack appears to have been part of the issue here:  

   [![b433386c-bf17-417e-998b-8bccb9936150](images/6099_001_bee1aafff26fea6a0e8aff4129b08e23903c9516_2_375x500.png)

   b433386c-bf17-417e-998b-8bccb9936150450×600 333 KB](images/6099_001_bee1aafff26fea6a0e8aff4129b08e23903c9516_2_375x500.png "b433386c-bf17-417e-998b-8bccb9936150")

Main question, is there anything we can do to alleviate this? I’ve seen some of the tip rack adapters that seem to just raise the tip pickup height 10mm or so, would that be a viable workaround here? We haven’t found anything out of tolerance in the recent PMs so it’s difficult to troubleshoot without a good culprit.

2. The trace file for the run that ended in the above picture was riddled with this message every few milliseconds, starting right after the firmware version spiel at the beginning of the run:

```
Execute method - error; Either BOF or EOF is True, or the current record has been deleted. Requested operation requires a current record.,
```

However, it never made the operator aware of any error until it tried to aspirate from that trough with the whole rack of tips. What does this message actually mean? I will note that I only recently learned of the recommended LogFiles size of ≤ 2 GB, and some of ours were well, *well* past that. That has since been rectified, but may have been a contributing factor to some of that weirdness.

---

## [Reply #2] Mykle (@NuggetScientific)
*Posted: 2025-05-27T22:25:53.861Z*

Is it passing Daily Maint Check?

-Phython guys, you need to make a Python Daily Maint program that can be used by all non Venus users. These daily checks are important! ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=13 ":slight_smile:")

---

## [Reply #3] Mykle (@NuggetScientific)
*Posted: 2025-05-27T22:28:41.504Z*

Another thought is to swap out the tip carrier. We see a lot of these left out in the sun do what we call ‘potato chipping’ where the twist slightly, causing position 1 or 5 top have poor preformance.

ALL (100%) of your carriers should be labeled with a silver sharpie. When you have problems, refernce that nubmer. “It was STAR H123, 2nd shift, Billy was the operator, Method XXXABC123, using carriers 14, 47 and 5.”  
Lots of variables, but the labeling of the carriers helps point out easy to solve problems in a lot of cases.

---

## [Reply #4] labrat (@labrat)
*Posted: 2025-05-27T22:46:00.373Z*

Yes to maintenance (daily and weekly), and yes we’ve tried swapping carriers. It does seem a bit more prevalent in the newer carriers (appx 1y/o) but it happens on multiple carriers, new and old. Usually not to this extent, but this isn’t the first time it’s picked up a whole rack of tips frame and all.

I do agree that swapping carriers would potentially avoid this specific issue, but I’m more aiming for a way to work around this issue rather than sidelining 1/3 of our tip carrier inventory because it can’t hold the racks.

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-05-28T13:24:11.622Z*

If it’s passing maintenance, then it shouldn’t be a positional issue with the instrument(s). So, it’s likely either a labware definition/teaching issue, carrier issue, or tip rack issue. If you could upload a method pkg along with a trace file in which a problem occurred, we can help assess.

Use [this link](https://download.hamiltonsupport.com/wl/?id=ztUaBHqQBnYresCYx5l1CG5rosE3ToFQ) to upload. Password is: Hamilton23

For possible carrier or tip rack issues, I would recommend reaching out to your local Hamilton support team to help investigate - if there are quality issues, we’d want to report this. Let us know if you need help getting in contact with them.

---

## [Reply #6] Stefan Golas (@Stefan)
*Posted: 2025-05-28T14:57:18.345Z*

PyHamilton goes through Venus so I still just use the classic Venus daily maintenance process when necessary

---

## [Reply #7] labrat (@labrat)
*Posted: 2025-05-30T19:51:02.365Z*

Method and trace file uploaded, let me know if there are any issues with those.

Preface, this was months ago (right when we first used the newer carriers about a year back), so I may be misremembering things: I had brought up the carrier issues to our FSE when they were out for an install/PM, and at the time it seemed like the issue was that they were too new and needed to wear in a bit. That’s been true for the other issue we were seeing then (‘tight’ carrier loading, irrespective of the loading tray angle), but the tip racks not fully clipping in hasn’t really gotten better. It seems like the inner support spindles/plate aren’t fully seated, causing them to sit slightly higher than they ought to, but they’ve been reseated several times.

---

## [Reply #8] Matthew Smith (@MatthewSmith_Hamilton)
*Posted: 2025-06-03T16:16:35.364Z*

[![image](images/6099_001_1646cec9da2c56ec5a794edd7634421802ee23af_2_281x500.jpeg)

image1448×2573 227 KB](images/6099_001_1646cec9da2c56ec5a794edd7634421802ee23af_2_281x500.jpeg "image")

  

[![image](images/6099_002_8f8dbade71b7e9a4325debe4e1baff5f63bd9a5a_2_281x500.jpeg)

image1448×2573 194 KB](images/6099_002_8f8dbade71b7e9a4325debe4e1baff5f63bd9a5a_2_281x500.jpeg "image")

  
We recently had a new revision to many of our carriers. From the first image which is the new revision you can see that there is no longer a removable center plate that holds the two support bars. If you have the previous revision (second image) where the metal plate can be removed then I have seen cases where the metal edge can shave off the inner plastic of the carrier where the plate fits into place. These shavings can force the plate to sit higher than it should and if it sits high enough then perhaps tip wafers will no longer be able to snap correctly into place.

---

## [Reply #9] Paul Gabriel (@LiquidHandlerler)
*Posted: 2025-08-07T17:51:26.072Z*

Hi All!

This isn’t exactly a catastrophic tip pick up error, but a tip pick up error nonetheless. I figured that I’d jump on this existing thread instead of creating a new one. We’re experiencing some tip pickup issues with our 1000 uL channels - we have a Vantage 2.0 with 12-span, currently running VENUS 6.3 with CO-RE II technology.

The operator is reporting that there is one channel which fails to pickup tips intermittently. Has anyone else experienced this before, and if so, what was your resolution? Did it have to do with a faulty stop disk or some defect in tip manufacturing?

The operator also reported that they were successful in picking up the tip after several retry attempts. They stated that the channel head may be aiming more to the right, and not towards the end of the tip opening. It’s weird because the instrument passes daily maintenance, and the same channel successfully picks up tips before / after this error.

Please see a snip of the error message below:  

[![image](images/6099_001_12a8971b48d22081084ef9366fbe65c286fd7e5c.png)

image1893×135 13.4 KB](images/6099_001_12a8971b48d22081084ef9366fbe65c286fd7e5c.png "image")

Thank you!

---

## [Reply #10] bowlineknot (@bowlineknot)
*Posted: 2025-08-07T18:13:37.182Z*

Wow, I can’t believe the operator spent over 30mins hitting retry. ![:sweat_smile:](https://labautomation.io/images/emoji/twitter/sweat_smile.png?v=14 ":sweat_smile:")

A channel alignment check and adjustment may be necessary, but I would check the tip carrier if there’s any obvious issue, i.e. was the tip frame placed incorrectly? was the tip carrier prongs not inserted correctly? Is there play with how the tip frame was loaded? is it biased towards one side?

---

## [Reply #11] colin wehrhan (@cwehrhan)
*Posted: 2025-08-07T22:48:48.178Z*

Daily maintenance does not check channel alignment, only pressure and CLLD.

---

## [Reply #12] Paul Gabriel (@LiquidHandlerler)
*Posted: 2025-08-08T11:52:09.131Z*

So probably not a stop disk issue, rather a channel alignment issue? It’s just weird that the tip pickup issue is intermittent and that it works most of the time. The only thing that’s consistent is that the same channel is affected when it does fail to pick up tips

---

## [Reply #13] labrat (@labrat)
*Posted: 2025-08-08T16:29:08.457Z*

My lab is in the same boat, it seems to only be an intermittent problem so we haven’t chased it further yet; the whole ‘picking up entire racks of tips’ was a bigger issue at the time. While I don’t know the status of the stop disks on ours, I’ve watched the attempted/failed tip pickup and it’s definitely out of alignment during the initial attempt, as well as some subsequent attempts after having it try the next position. It’s been a while but I believe it would successfully pick up a tip after getting to the next column of tips, aka changing the X position rather than just the Y.

---

## [Reply #14] Kalpesh Gupta (@Kalpesh)
*Posted: 2025-09-03T19:38:11.974Z*

two possible solution is that 1 channel is not alligned and that why it is missing sometime, a quick channel adjustment should fix that.  
Second if it is happening on particualr carrier or position then that may be off and u need a new one or updated one.

---
