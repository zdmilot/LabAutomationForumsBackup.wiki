# Dynamic Action Group Durations

- **Topic URL:** https://labautomation.io/t/dynamic-action-group-durations/2367
- **Topic ID:** 2367
- **Total Posts:** 5

---

## [Question #1] Gareth Price (@Gareth)
*Posted: 2023-10-30T09:27:48.635Z*

Hi,

We’ve historically not used action groups, but am trying them out now. The method I’m trying them in is quite dynamic in its range - it can prepare 1-4 plates with differing numbers of dilution steps etc, so I think that updating the duration to the mean will probably make the predicted duration for most assays incorrect.

I’d like to use the Scheduling interface etc, but is there a way we can pass in durations to each action group through variables? For e.g., if I were to predict a duration elsewhere in the method, can I pass it in? Otherwise, it seems this feature is really quite limited and I’ll have to go back to using statusdialogs etc…

Thanks in advance.

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-10-30T13:00:00.555Z*

Hi [@Gareth](/u/gareth),

Actions in VENUS do not allow the use of a variable to drive the expected duration. However, Dynamic Scheduler allows the use of Activities which can use a variable, see below. Note that Scheduler comes standard with VENUS 6, but is a separate installer for previous versions of VENUS. Also, a method with Activities can still be run normally without the need for a Workflow.

There is an option to set an expected duration for an Activity along the top of the parameter window:

![image](images/2367_001_c133cbed0937be40a4e7076c790235b38490d694.png)

The expected duration can be calculated outside the Activity and passed to it by way of a variable:

![image](images/2367_002_36e4a6e84f96a2bcc7c12ea169743264525728b1.png)

The expected durations can be confirmed in Run Control by scheduling the method/workflow:

[![image](images/2367_003_a2eaf0303fd2654e1616addb06bddde5eac600ee_2_517x108.png)

image1045×219 13.7 KB](images/2367_003_a2eaf0303fd2654e1616addb06bddde5eac600ee_2_517x108.png "image")

It is possible to convert Actions and Activities within a pre-existing method by opening the method in Method Editor, going to the Method menu, and selecting the “Replace Activities with Actions” option at the bottom of the drop-down:

![image](images/2367_004_1807ca9fa24dbfd386072d001713f43fdb52a915.png)

Thank you,  
Dan

---

## [Reply #3] Gareth Price (@Gareth)
*Posted: 2023-10-31T09:28:38.882Z*

Thanks Dan, that’s really interesting, thanks! Is the separate installer for previous VENUS versions a cost or free? Could you provide it here if it is free, please? Thanks again.

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-10-31T12:38:11.180Z*

Hi Gareth,

I recommend you follow up with your local sales and support team for the Scheduler installer. If you need any help getting in contact with them, please message me!

Thank you,

-Eric

---

## [Reply #5] Gareth Price (@Gareth)
*Posted: 2023-10-31T13:23:30.349Z*

Will do, thanks Eric.

---
