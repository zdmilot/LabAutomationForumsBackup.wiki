# Timers w. offset time?

- **Topic URL:** https://labautomation.io/t/timers-w-offset-time/2372
- **Topic ID:** 2372
- **Total Posts:** 5

---

## [Question #1] Rasmus Bøker Christensen (@RasmusChristensen)
*Posted: 2023-10-31T09:40:26.538Z*

Hi,  
I’m really hoping that some of you guys can help me out. I’m struggling with setting up timers with offset time.

My set up is an incubator set up with one timer. While the incubator is running, I have a parallel process where I add different solvent to a plate on a heated shaker. After addition of solvent, I would like the timer on the shaker to run in the remaining time - the incubator is running - so they stop at the same time.

How is this possible to set up in Venus…?

Kind regards,

Rasmus Christensensen  
(Timer Newbie)

---

## [Reply #2] Gareth Price (@Gareth)
*Posted: 2023-10-31T10:38:54.561Z*

You know how long you set the first timer for. You can then read the elapsed time of timer1’s handle into a variable. Subtract the elapsed time from timer1 duration and set timer2 to that.

---

## [Reply #3] Rasmus Bøker Christensen (@RasmusChristensen)
*Posted: 2023-11-01T12:43:24.561Z*

Hi Gareth,

Thanks for the help ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

That worked like a charm.

/Rasmus

---

## [Reply #4] Gareth Price (@Gareth)
*Posted: 2023-11-01T17:46:20.757Z*

Glad I was helpful for once! ![:smiley:](https://labautomation.io/images/emoji/twitter/smiley.png?v=12 ":smiley:")

---

## [Reply #5] Stefan Golas (@Stefan)
*Posted: 2023-11-01T20:47:16.304Z*

You are always helpful!

---
