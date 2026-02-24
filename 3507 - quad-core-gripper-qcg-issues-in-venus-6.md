# Quad CORE Gripper (QCG) Issues in Venus 6

- **Topic URL:** https://labautomation.io/t/quad-core-gripper-qcg-issues-in-venus-6/3507
- **Topic ID:** 3507
- **Total Posts:** 11

---

## [Question #1] Bradley Bare (@BirdBare)
*Posted: 2024-04-23T18:51:55.750Z*

Hi,

For some reason we are having sooo many issues picking up the QCG in Venus 6. We never had this many errors in VOV. Can I get an explanation of what the Hamilton is doing when it attempts to pick up the QCG? It would really help me troubleshoot.

NOTE: We created a small metal riser to increase the z-height of the QCG slightly. I won’t go into why but do be aware we also increased the z-height of the labware in the deck layout respectively.

[![image](images/3507_001_aa4d268f884b0706b48810e8e78533261d2bc160.png)

image1044×214 10.8 KB](images/3507_001_aa4d268f884b0706b48810e8e78533261d2bc160.png "image")

---

## [Reply #2] John (@Kastronaut)
*Posted: 2024-04-23T19:07:47.534Z*

Hello! I hope this feed can showcase some similar issues we saw with the [QCG pickup issues](https://labautomation.io/t/qcg-hardware-errors-on-vantage/2760).

TLDR; Hamilton knows of this inconsistent pickup and you have to keep the metal tabs on either side touching quick snug to ensure repeatable pickups. I hope someone from their side can corroborate this as well!

---

## [Reply #3] Bradley Bare (@BirdBare)
*Posted: 2024-04-23T19:10:30.972Z*

Ah I missed that thread!

Have you 100% confirmed it is the metal tabs? We used a firmware command to disable the metal tab pickup check. I think the QCG tool pickup error may be something else entirely.

I really hope it isn’t the tabs… LOL

---

## [Reply #4] John (@Kastronaut)
*Posted: 2024-04-23T19:23:11.130Z*

No worries! It doesn’t have that resolution evident on it so wanted to clarify that for ya since now I’m not so certain that our problem is exactly yours ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

We essentially confirmed this through swapping with other QCGs that were new and not nearly as bent as those previous - I will dig into our notes and get back to you if there is additional information on it.

---

## [Reply #5] Bradley Bare (@BirdBare)
*Posted: 2024-04-23T19:34:35.201Z*

Ah good to know! I just bought a new QCG and the issue did not improve. I’ll hunt down the firmware command so you can see if that helps.

See this thread:

![](images/3507_001_48.png)
[Quad Gripper Error Handling on Vantage](https://labautomation.io/t/quad-gripper-error-handling-on-vantage/2031) [Venus Questions](/c/hamilton-venus/venus-questions/31)

> Hi,
> Sometimes when I use the quad grippers on my Vantage system, the grippers will refuse to pick up the labware randomly. I was wondering if anyone knows how have error handling for situations like these? I initially wanted to use the “begin error handling by user” command but the gripper steps do not contain any return values for errors. Anyone have any suggestions for this?

Edit: And now I see you are already aware of this ![:laughing:](https://labautomation.io/images/emoji/twitter/laughing.png?v=12 ":laughing:")

---

## [Reply #6] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-04-24T13:46:09.628Z*

Hi [@BirdBare](/u/birdbare),

The process of the channels picking up the QCG is similar to the process of the channels picking up tips. The coordinates need to be accurate so the o-rings can align with the grooves in the QCG. The coordinate most likely to cause issues is Z, and most often the Z would be too high in the deck layout relative to the actual position on the instrument. Incorrect labware definitions or obstructions in the QCG could also lead to pick up issues; compressed air can often with the latter.

Thank you,  
Dan

---

## [Reply #7] Bradley Bare (@BirdBare)
*Posted: 2024-04-24T14:05:42.263Z*

[@DanHartman\_Hamilton](/u/danhartman_hamilton)

So I’ve noticed through trial and error that the z-height does not appear to be taken into account when picking up the QCG. I’ve made the z-height ridiculously high and ridiculously low but the channels will always move to the same position (basically move down until the stepper notices resistance).

I will try to fine tune the z-height again but I worry the pick-up mechanism is more complex for the QCG.

---

## [Reply #8] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-04-24T16:29:56.676Z*

Hi [@BirdBare](/u/birdbare),

I double-checked the commands for Tip Pickup and QCG Pickup on the firmware level, and can confirm that they are very similar and both take into account the Z-coordinate. One of the parameters is for “end of tip picking up process”, which is the expected height of the ‘tip shoulders’ inside the QCG. I tested and confirmed that this parameter also changes with adjustments to the Z-coordinate on the deck layout.

With this, I suggest making sure that there is only one instance of the QCG labware on your deck layout, that the sequence referencing this labware definition is correct, that the labware definition itself is correct, and that there aren’t any commands in your methods that might adjust this location during runtime.

Thank you,  
Dan

---

## [Reply #9] Bradley Bare (@BirdBare)
*Posted: 2024-04-24T17:03:28.643Z*

Thank you Dan!

---

## [Reply #10] Bradley Bare (@BirdBare)
*Posted: 2024-04-25T16:58:47.571Z*

[@DanHartman\_Hamilton](/u/danhartman_hamilton)

Do you have tips for training the QCG? I removed the riser to temporarily test a non-rising QCG pickup. I snapped the QCG to the deck but I still have intermittent pickup errors.

I wouldn’t assume I need to train the z-height if snapped to the deck, but I am willing to try.

Thanks!

---

## [Reply #11] Bradley Bare (@BirdBare)
*Posted: 2024-04-25T19:08:25.088Z*

User error was the cause of this issue. I appreciate all the support fixing an issue I caused.

Thank you!

---
