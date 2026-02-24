# Venus Scheduler, can you wait to start an Activity in one Task until another Task completes?

- **Topic URL:** https://labautomation.io/t/venus-scheduler-can-you-wait-to-start-an-activity-in-one-task-until-another-task-completes/4361
- **Topic ID:** 4361
- **Total Posts:** 7

---

## [Question #1] Travis (@tgraham)
*Posted: 2024-08-17T13:21:44.209Z*

Hi all,

I am looking to optimize my scheduling for my protocol. My platform is a Hamilton STAR with an external Arm, Washer, Incubators, and a Reader.

My workflow is to

1. Prepare X number of MSD Assay Plates with Block and begin their incubation.
2. Prepare X number of Intermediate Plates and incubate those simultaneously.
3. Transfer contents of each Intermediate Plate to one of the Assay Plates.
4. Continue Assay Plate incubations.

Right now I play with the Assay Plate’s incubation Activity Duration in order to get it to Incubate long enough for the Intermediate Plates to finish their Incubation and be back out on the deck for the transfer to the corresponding Assay Plate.

Is there a way to instead make some kind of Trigger or Event at scheduling time in my method so that when building the Schedule, the Transfer from the Intermediate to its Assay Plate waits for the Scheduling of its Intermediate Plate to complete?

I know you can have entire Tasks wait for the start of another Task, but is there a way to have an Activity within a Task wait for the completion of another Task via some kind of Event Trigger?

Here’s a picture of my schedule that should help.

[![image](images/4361_001_51a20302bbf2a16531a043201d6c565c0727caa5_2_690x135.png)

image2046×402 45.4 KB](images/4361_001_51a20302bbf2a16531a043201d6c565c0727caa5_2_690x135.png "image")

Thanks in advance!

---

## [Reply #2] Huajiang Wei (@Huajiang)
*Posted: 2024-08-18T13:47:13.679Z*

I think that you can move the step of second incubation for assay plate to transfer content from intermediate plate to assay plate. In the workflow, use ActivateAfter to activate the task of transfter contents and second incubation (No 3 ) after the task of preparation of assay plate and first incubation (No 1). I think then you can do what you want. But you have to write you own workflow with hsl.

---

## [Reply #3] Travis (@tgraham)
*Posted: 2024-08-18T14:29:06.663Z*

Hi Huajiang,

Thanks for the reply.

In my workflow the Assay Plate Task has the Transfer Intermediate Plate to Assay Plate Activity between the two incubations already.

I’d like a way to make this Activity wait for the completion of the Intermediate Plate Incubation Task.

If I move the Intermediate Plate to Assay Plate Transfer and Second Assay Plate Incubation to the end of the Intermediate Plate Incubation, then it just moves the same problem where I want the Transfer Activity to wait for the completion of the Assay Plate first Incubation.

Does anyone know of a function where you can force an Activity within a Task to wait for the Completion of another Task during Scheduling?

Please let me know if I misunderstood your response.

[![image](images/4361_001_7c2f6a24a0f84d7d10659dcc26701df9fdc9082f_2_690x162.png)

image1557×367 43.7 KB](images/4361_001_7c2f6a24a0f84d7d10659dcc26701df9fdc9082f_2_690x162.png "image")

Thanks!

---

## [Reply #4] Huajiang Wei (@Huajiang)
*Posted: 2024-08-18T23:39:47.439Z*

I do not know how you activate your task, but following is the explaination for ActivateAfter and ActivateBefore from help file of venus. I think that you did not set the relationship between Assay plate and Intermediate plate.

[![image](images/4361_001_2b68f430589ec14c2910ef397f8f8b82a6e82a50.png)

image1922×588 18.1 KB](images/4361_001_2b68f430589ec14c2910ef397f8f8b82a6e82a50.png "image")

---

## [Reply #5] Huajiang Wei (@Huajiang)
*Posted: 2024-08-19T00:47:01.573Z*

set relationship for task when activating task

[![微信图片_20240819084508](images/4361_001_6cece1d05cdac99af907b6f44dc4fe0d1fb90f54.png)

微信图片\_20240819084508643×827 18.9 KB](images/4361_001_6cece1d05cdac99af907b6f44dc4fe0d1fb90f54.png "微信图片_20240819084508")

---

## [Reply #6] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-08-19T16:26:11.405Z*

Hi [@tgraham](/u/tgraham)

There isn’t an explicit planning directive within an activities’ settings to directly bind it’s planning behavior in relation to the status of another external task, but there are several ways to accomplish what you are looking for.

Ultimately, I find that the easiest programmatic approach is to break up the tasks which require such activity dependency requirements into multiple separate tasks (methods), in which the activity in question is the first activity in the separated task. This uses the task activation behaviors that [@Huajiang](/u/huajiang) referenced above, where the first task of the ‘second’ assay plate is not allowed to be planned until the task ID of the first task of your schedule is complete.

This would result in the following planned schedule (assuming there isn’t a resource unit limit for all of the concurrent incubations):

[![image](images/4361_001_b2897138e6365dcc85f43de3408676e556b78d1e_2_690x225.png)

image1953×639 188 KB](images/4361_001_b2897138e6365dcc85f43de3408676e556b78d1e_2_690x225.png "image")

This will result in the most control without resorting to more ‘abstract’ techniques.

That said, if you have an aversion to splitting tasks into a new structure, then there are still options:

My recommendation would be to influence the intended activity planning by ‘manipulating’ scheduling constraints with resources. For this case, I would add a new non-physical resource to the system deck. This resource would have only 1 unit (numeric mapping is fine). For the FIRST task planned, you could have an alternate incubation activity that requires use of this non physical resource unit.

For the FIRST second assay plate task, you would then have an alternate version of the leading activity which requires use of this resource.

Because there is only one resource unit available for this ‘fake’ resource, the activity you want to delay until the end of the first incubation will not be able to be planned until the fist incubation is complete.

[![image](images/4361_002_c871605b20574383a2a3fcfc473e94b342f990a3_2_690x163.png)

image1945×462 223 KB](images/4361_002_c871605b20574383a2a3fcfc473e94b342f990a3_2_690x163.png "image")

Due to the existing resource constraints of the other tasks, the planned schedule will fall into place automatically without having to use resource tricks in the subsequent tasks.

Hopefully this example makes sense. Let me know if you have any questions.

Thanks.

-Nick

---

## [Reply #7] Travis (@tgraham)
*Posted: 2024-08-19T23:54:49.384Z*

Thanks for your responses.

I’ve tried a few of them with limited success. I really don’t want to rewrite my workflow and methods yet to put the second Assay Incubation at the end of the Intermediate Plate Incubation but I might have to.

It’s disappointing there isn’t a way to wait to schedule activities until other activities in other tasks complete. There seems to be all of these functions and libraries for Scheduling but I use the same 3, figured maybe there is something I don’t know about.

I think your virtual resource suggestion will work if I rewrite my code.

The schedule is coming up with Schedules like this

[![image](images/4361_001_e9fa94ffebd2a8a13584596baf45d1ccbffad848_2_690x118.png)

image2370×408 45.9 KB](images/4361_001_e9fa94ffebd2a8a13584596baf45d1ccbffad848_2_690x118.png "image")

When if it would just shift the Intermediate Plates to the left it could with no conflicts, but doesn’t.

[![image](images/4361_002_e685322a1a7724198e143f9316bbe935d2484739_2_690x136.png)

image2030×401 44.2 KB](images/4361_002_e685322a1a7724198e143f9316bbe935d2484739_2_690x136.png "image")

Thanks again for your time.

---
