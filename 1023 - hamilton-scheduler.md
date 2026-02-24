# Hamilton scheduler

- **Topic URL:** https://labautomation.io/t/hamilton-scheduler/1023
- **Topic ID:** 1023
- **Total Posts:** 2

---

## [Question #1] Kalpesh Gupta (@Kalpesh)
*Posted: 2023-02-02T01:42:20.781Z*

Hello All,

I am just wondering if anyone here use Hamilton scheduler. we are writing a complex procedure and wondering its good to use Venus or use Scheduler. AS this system will have robotics arms and several other equipment attach to it.

Any thoughts/suggestions/expiernce will be appreciated

Thanks

---

## [Reply #2] Kyle Cook - www.GeNovu.com (@KyleCook_GeNovu)
*Posted: 2023-02-02T01:49:22.760Z*

Its up to you to determine if your process would benefit from scheduling over a linear process. If your process is static and the throughput low you can write an optimized linear method. The more plates and more variability from run to run you’re going to want scheduling. The Hamilton Venus scheduler is great for building complex workflows with many off deck integrated devices.

---
