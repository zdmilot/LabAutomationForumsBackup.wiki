# Timestamp from step return?

- **Topic URL:** https://labautomation.io/t/timestamp-from-step-return/3863
- **Topic ID:** 3863
- **Total Posts:** 7

---

## [Question #1] Gareth Price (@Gareth)
*Posted: 2024-06-19T13:12:33.540Z*

Hi

Is there any way of getting the timestamp of a single step from a bound step return?

I don’t think I’d be able to use any of these:  
![image](images/3863_001_c41fb11032d990ee4f8f4149692d55ed26b7fd71.png)

Thanks!

---

## [Reply #2] Nathan Shapiro (@NathanShapiro_JSat)
*Posted: 2024-06-19T17:06:56.033Z*

Dumb question but can you trace out the command and use the timestamp from the trace? Beyond that I can look into more HSL centric ways…

---

## [Reply #3] Gareth Price (@Gareth)
*Posted: 2024-06-20T08:20:55.882Z*

I guess so, but I’d rather not to have to do that as I’d be worried about reading during writing etc. If there was a HSL way that would be much better.

---

## [Reply #4] Huajiang Wei (@Huajiang)
*Posted: 2024-06-20T09:14:16.566Z*

I think there is no information of timestamp in step return, so you can not get any timestamp from step return, but you can use current time as timestamp.

---

## [Reply #5] Nathan Shapiro (@NathanShapiro_JSat)
*Posted: 2024-06-27T18:10:23.343Z*

Can you give more information around what you’re trying to do with the time stamp? Is this to track time for a process step live? Or is it for audit purposes after a run? Having a better understanding here will help me give you more advice on how to approach that.

---

## [Reply #6] Nathan Shapiro (@NathanShapiro_JSat)
*Posted: 2024-06-27T18:11:18.562Z*

Yeap thats correct. The default mechanism is to use trace out for time stamp / step log in trc file to capture the time event. But there are tricks that could be employed to achieve the necessary result…

---

## [Reply #7] Gareth Price (@Gareth)
*Posted: 2024-06-27T22:10:19.039Z*

More like an audit at the end of the run - at the moment we log whether an aspirate/dispense occurred with any errors, and what the recoveries were, by using the information bound from the return from single steps, and of course I could trace out timestamps and do a seemingly convoluted read/parse loop. But really thats the tracestamp of the trace, not the aspirate/dispense. I could also just get current date etc and pass it in via a step argument, but I was hoping there was a neater way to use the returns/some other way to get exact timing of the aspirate/dispense step. Hope that clarifies my intention!

---
