# Firmware command to move iSwap out of the way

- **Topic URL:** https://labautomation.io/t/firmware-command-to-move-iswap-out-of-the-way/5843
- **Topic ID:** 5843
- **Total Posts:** 4

---

## [Question #1] Mike (@mwm)
*Posted: 2025-04-09T11:43:44.680Z*

Hi all,

I have a STAR that has an iSWAP equipped. I am trying to move some Integra automation friendly reservoirs with my CORE grippers, and they keep clipping the corner of the iSWAP due to the tabs on these reservoirs. Is it possible to angle or slightly move the iSWAP with a firmware command?

Thanks

---

## [Reply #2] Duane Currier (@DCurrier)
*Posted: 2025-04-09T17:00:39.219Z*

I’ve had the same problem with a different labware. I used the VirtualLabware library to shift the location that the CORE grippers picked up the labware. You have to shift the pick and place locations and make sure you shift them back after the move.

---

## [Reply #3] Mike (@mwm)
*Posted: 2025-04-09T17:59:16.152Z*

Thanks DCurrier! That is a great potential solution. I’m a bit concerned with doing an offset pickup as these are 300mL open reservoirs and also have a very narrow grip spot on the one side. I’ll definitely give it a try, but I would still be interested to know if there is a firmware command to move the iSWAP or shift it slightly.

[Integra Reservoir Link](( [Non-gasket reservoir lid for automated workflows | INTEGRA](https://www.integra-biosciences.com/global/en/stories/you-asked-we-listened-new-non-gasket-reagent-reservoir-lid)))

---

## [Reply #4] Mike (@mwm)
*Posted: 2025-04-21T12:31:43.912Z*

Is anyone aware of a firmware command to move the iSwap out of the way?

---
