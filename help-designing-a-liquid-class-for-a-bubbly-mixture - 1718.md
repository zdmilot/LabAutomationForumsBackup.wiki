# Help designing a liquid class for a bubbly mixture

- **Topic URL:** https://labautomation.io/t/help-designing-a-liquid-class-for-a-bubbly-mixture/1718
- **Topic ID:** 1718
- **Total Posts:** 2

---

## [Question #1] Samuel Tomp (@STomp)
*Posted: 2023-06-19T23:58:46.797Z*

Has anyone done any work in designing liquid classes for liquids that foam up quite easily? Something that behaves like a solution of SDS.

---

## [Reply #2] John (@jnecr)
*Posted: 2023-06-20T12:09:53.989Z*

I have worked with foamy solutions in the past and what worked for me was slowish dispenses and aspirating more than you are going to dispense. This ensured that you could hit the volume you needed without introducing any extra bubbles. Blowouts are your nemesis with foamy solutions, so avoid them as much as possible.

Hopefully you don’t need to mix, but if you do, I always leaved the tips completely submerged and again be very careful with introducing air into your wells. Sometimes this may mean losing a bit of your solution at the end of the mix by leaving just a bit of solution in the tips.

---
