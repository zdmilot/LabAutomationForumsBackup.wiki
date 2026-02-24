# Skipping multiple steps during run

- **Topic URL:** https://labautomation.io/t/skipping-multiple-steps-during-run/6215
- **Topic ID:** 6215
- **Total Posts:** 3

---

## [Question #1] InnerKK (@InnerKK)
*Posted: 2025-06-24T01:00:34.028Z*

Hi All!

I was wondering if there is a way to skip groups of steps during a run. I have pipetting steps grouped based on the sequence that is created in the beginning of the run, with up to 7 different sequences with 7 different groups. The problem arises because sometimes one or more of those sequences don’t actually contain anything. Now the robot does skip the actual pipetting part because there’s no sequence, but it still picks up and then discards the tips that were supposed to be used for that step. This isn’t a huge deal, but if there is a way I can have it skip those groups that would be great. I wanted to use an if else statement like if MM1 = 0 then move on to the next group MM2, but I can’t figure out how to make it ignore all the steps in a whole group or have it “move on” to the next group. If anyone has any suggestions I would greatly appreciate it!

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-06-24T14:37:58.997Z*

Hi [@InnerKK](/u/innerkk) ,

If you place a grouping around your pipetting and are building your sequences on the fly (IE sequences can be empty if they are not needed for the run) you can get the Total using the HSLSeqLib library and use the return value for your if statement.

[![image](images/6215_001_4f33966be3852142e8c93a9ca8f7b2d5737591b5.png)

image419×180 9.94 KB](images/6215_001_4f33966be3852142e8c93a9ca8f7b2d5737591b5.png "image")

A similar approach can be done if the steps are inside a submethod instead of a group. In this example if the input sequence is empty, I exit the submethod instead of proceeding to the pipetting steps.

[![image](images/6215_002_78dcf002c7231dff3397aa8adc0ac26c2db00718.png)

image437×261 13.7 KB](images/6215_002_78dcf002c7231dff3397aa8adc0ac26c2db00718.png "image")

---

## [Reply #3] InnerKK (@InnerKK)
*Posted: 2025-06-24T16:40:04.172Z*

That was exactly what I needed! Thank you so much!!

---
