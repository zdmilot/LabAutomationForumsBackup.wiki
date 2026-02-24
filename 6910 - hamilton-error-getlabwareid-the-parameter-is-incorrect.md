# Hamilton Error: GetLabwareID() - The Parameter is incorrect

- **Topic URL:** https://labautomation.io/t/hamilton-error-getlabwareid-the-parameter-is-incorrect/6910
- **Topic ID:** 6910
- **Total Posts:** 3

---

## [Question #1] David T (@trand16)
*Posted: 2025-11-20T16:29:50.053Z*

Hey!

Has anyone seen this issue before with Hamilton where the library for:

GetLabwareID() returns a ‘The parameter is incorrect.’?

2025-11-20 11:12:05> Microlab� STAR : Main - error; An error occurred while running Vector. The error description is: Cannot dispense before aspiration. One or more channels were not used in the previous aspiration. (0x28 - 0x2 - 0x80a)  
2025-11-20 11:12:05> Microlab� STAR : 1000ul Channel Dispense (Single Step) - complete with error; An error occurred while running Vector. The error description is: Cannot dispense before aspiration. One or more channels were not used in the previous aspiration. (0x28 - 0x2 - 0x80a)

Thanks!!

[![Untitled](images/6910_001_fc36900d986635dbe81250f71f576cef0d22b34e_2_690x389.png)

Untitled1913×1080 350 KB](images/6910_001_fc36900d986635dbe81250f71f576cef0d22b34e_2_690x389.png "Untitled")

---

## [Reply #2] John (@Kastronaut)
*Posted: 2025-11-20T18:44:33.259Z*

Perhaps unrelated, but it appears you are ejecting a tip, then have a dispense step immediately after? Is that right?

---

## [Reply #3] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-11-21T18:34:43.335Z*

For the StepReturn Library error, are you using the **GetPositionFromNum** function to get the index in the **GetLabwareId** command?

[![image](images/6910_001_89cf71fff6d1481d7cf19d71e2cd425292132688.png)

image919×406 52.6 KB](images/6910_001_89cf71fff6d1481d7cf19d71e2cd425292132688.png "image")

The reason this is important is not all channels will be inside the step return if the channels were not used. For example: If only 3 channels were used (1,3,4) the step return library will return with 3 on the **GetNumberOfPositions**. If you use the loop index for the **num** parameter it would throw this error on loop 2 because channel 2 was not used.

Using **GetPositionFromNum** would change that 2 to 3 because the second index in the step return is channel 3 which is used for the parser.

If you could include more of the trace, that could be used to determine the pipetting error. I’m guessing the channel pattern may be utilizing a channel that was ejected or was never aspirated prior.

---
