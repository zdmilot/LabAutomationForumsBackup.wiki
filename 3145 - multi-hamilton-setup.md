# Multi-Hamilton setup

- **Topic URL:** https://labautomation.io/t/multi-hamilton-setup/3145
- **Topic ID:** 3145
- **Total Posts:** 7

---

## [Question #1] Steven Osborne (@StevenO)
*Posted: 2024-03-08T13:02:18.414Z*

Hi all,

I’m doing a bit of exploring Venus’ capability and was wondering if anyone has been using Venus for controlling multiple Hamiltons?  
If so how was this setup? is there an additional installation required for a single venus installation. Or done by VM’s per instrument?

Many Thanks,  
Steven

---

## [Reply #2] Giacomo Carnevale (@SGA-CRNGCM)
*Posted: 2024-03-09T11:18:53.915Z*

By multiple Hamiltons you mean multiple liquid handlers?

---

## [Reply #3] Gareth Price (@Gareth)
*Posted: 2024-03-11T09:42:55.551Z*

AFAIK venus only controls one physical liquid handler. You’re probably best looking at schedulers/orchestrators.

---

## [Reply #4] Steven Osborne (@StevenO)
*Posted: 2024-03-12T11:55:15.569Z*

Yep, so 1 computer with multiple attached Hamiltons is not possible to manage through Venus?

---

## [Reply #5] Camillo Moschner (@CamilloMoschner)
*Posted: 2024-03-12T13:25:22.208Z*

To my knowledge, this is not possible with VENUS (though someone might have a Hamilton library somewhere?).

If you are okay with learning some Python programming, controlling multiple Hamilton liquid handlers attached to one machine is possible with PyLabRobot.

---

## [Reply #6] Gareth Price (@Gareth)
*Posted: 2024-03-12T14:24:42.505Z*

No, I don’t think so.  
An orchestrator is the way to go I think, even if you were to use pyHamilton to actually run the method itself.

---

## [Reply #7] Huajiang Wei (@Huajiang)
*Posted: 2024-03-13T09:15:00.309Z*

I saw a document about controlling multiple STAR with Venus software many years ago, I forgot the exact steps, but I think it is possible.  
to do that, you have to

- change the setting of STAR through service software
- create a new .config File based on ML\_STAR.config
- create a new Instrument in registry

---
