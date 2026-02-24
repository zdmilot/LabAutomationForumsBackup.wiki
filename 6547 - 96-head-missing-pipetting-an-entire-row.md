# 96 Head missing pipetting an entire row

- **Topic URL:** https://labautomation.io/t/96-head-missing-pipetting-an-entire-row/6547
- **Topic ID:** 6547
- **Total Posts:** 2

---

## [Question #1] David T (@trand16)
*Posted: 2025-09-09T16:43:18.927Z*

Has anyone seen where a Hamilton Venus run misses dispensing from a 96 head from a reagent container into a plate? Like the reagent container had plenty solvent. But solvent never got transferred into the entire Row H of a 96 deep well plate. Thanks!

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-09-09T17:15:07.153Z*

Can you provide some more details on your setup (if you’re using cLLD, what submerge depth, volume, liquid, etc.)?

If not everything is level and you’re using cLLD, it’s possible that the A1/B2 channels detected liquid but the channels in row H are just above the found liquid.

Also, bubbles in reservoir can be a concern as they tend to be along the edges so be mindful of that.

I recommend performing a quick check with water by aspirating from a fixed height to ensure that the tips are in the liquid when the aspirate occurs and confirm that it dispenses. If that works, then you can teach a position using the 96 head and see if the topmost rows make contact with the bottom of the plate before the bottom rows. From there you can determine if the plate site isn’t level, or if head isn’t level, etc.

Also - I’ll ask to have this post moved to the Hamilton category.

Thanks,

Eric

---
