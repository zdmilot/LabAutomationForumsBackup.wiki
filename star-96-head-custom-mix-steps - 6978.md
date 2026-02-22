# STAR/96-Head: Custom Mix Steps

- **Topic URL:** https://labautomation.io/t/star-96-head-custom-mix-steps/6978
- **Topic ID:** 6978
- **Total Posts:** 2

---

## [Question #1] Myrto (@TheodoraMyrtoNYC)
*Posted: 2025-12-05T17:06:28.275Z*

Hi all,

I’m trying to implement a mixing method on a 96-head (STAR) where the head stays in the liquid (no full retract between cycles). Goal:

- 10 mixing cycles with 300 ul filtered clear tips
- Aspirate = fast (60 ul/s), Dispense = slow (20 ul/s)
- Last cycle = extra-slow dispense to minimize sample retention in tips (5 ul/s)
- Do not fully retract the tips or move them all the way up/down between cycles. I want tips to remain immersed and only change piston flow rates and liquid level if cLLD enabled

I’ve experimented with loops of aspirate/dispense but the head keeps moving a lot. Does anyone have experience getting per-cycle flow-rate control (and a slower final dispense) while keeping the tips submerged? If mixing/pre-rinsing with an aspirate step then the flow rate is always determined by the aspirate settings.

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-12-05T18:20:59.014Z*

I recommend checking out the STAR Tools Suite and the following relevant threads. Let us know if this meets your needs!

![](images/6978_001_48.png)
[Multi-point mixing while keeping the tip in the well the entire time](https://labautomation.io/t/multi-point-mixing-while-keeping-the-tip-in-the-well-the-entire-time/3682) [Hamilton (Venus)](/c/hamilton-venus/7)

> Hi there! I am wondering if anyone here knows if there is a way to do multi-point mixing in a well without picking up the tip and putting it back into the well every time the position switches. Currently I am doing this with a virtual labware shift between each mix, mixing in the middle, then up down left right. I want to perform something similar but with a 384 well plate, since the wells are a lot smaller I would like the tip to remain in the well for the entirety of the mix

![](images/6978_002_48.png)
[Hamilton CORE Head Inverse Mixing](https://labautomation.io/t/hamilton-core-head-inverse-mixing/6416) [Hamilton (Venus)](/c/hamilton-venus/7)

> Hey all! Could use some suggestions. In my lab, we are trying to pipette mix some particularly thick liquids that are also prone to settling. What we have found is that the two “normal” mixing methods that Venus provides are to have the tips stay stationary or to have it move down with the aspirate and up with the dispense. This has proved ineffective, and what I want to do is “inverse mixing,” where the liquid is aspirated from the bottom and then dispensed into the top of the same well. Has an…

---
