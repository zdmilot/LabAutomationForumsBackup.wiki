# How does the Venus "Liquid Following" option map to firmware commands?

- **Topic URL:** https://labautomation.io/t/how-does-the-venus-liquid-following-option-map-to-firmware-commands/6230
- **Topic ID:** 6230
- **Total Posts:** 4

---

## [Question #1] ferry (@ferry)
*Posted: 2025-06-25T17:35:54.767Z*

I noticed that in the firmware reference for the “**Aspiration of liquid** **using CoRe 96 Head**” (command `C0EA`), there is no boolean that directly maps to the Venus option “Liquid Following”.

How does Venus translate the liquid following option to firmware?

It would seem like liquid following happens at the firmware level since the Aspirate firmware command expects values such as

- Tube 2nd section height measured from “zm”
- Tube 2nd section ratio

Which would make you think that liquid following happens at the firmware level, since it varies depending on the geometry of the well and the liquid class afaik.

Does anyone know if liquid following is done in Venus? Or does it happen in firmware?

---

## [Reply #2] ferry (@ferry)
*Posted: 2025-06-25T18:04:44.268Z*

After a deeper dive:

The only firmware option that changes when having liquid following on/off is:

- Liquid surface sink distance at the end of aspiration

But it’s not exactly clear to me what this option changes. It seems to change based on labware, but not based on immersion depth.

---

## [Reply #4] ferry (@ferry)
*Posted: 2025-06-25T18:27:15.949Z*

And what does that parameter describe?

I don’t think that it’s how much to go down during the whole aspirate step, from my testing it looks like it’s measuring how much to stay above the absolute bottom of the well at the end of the aspirate step (I understand that the two values are almost the same).

It also remains unclear to me why we’re passing in well geometry at the firmware level

---

## [Reply #5] Roooo (@Roooo)
*Posted: 2025-06-27T06:28:27.150Z*

I don’t know the purpose, but from what I can tell “Liquid surface sink distance at the end of aspiration” is how far would the head need to descend while aspirating in order to pipette the correction curve adjusted volume if it started pipetting at the top of the container, but only based on the definition of the top segment of the container.

---
