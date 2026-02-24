# Error Cannot dispense before aspiration. One or more channels were not used in the previous aspiration

- **Topic URL:** https://labautomation.io/t/error-cannot-dispense-before-aspiration-one-or-more-channels-were-not-used-in-the-previous-aspiration/4757
- **Topic ID:** 4757
- **Total Posts:** 4

---

## [Question #1] bryank (@bryank)
*Posted: 2024-10-23T05:26:54.754Z*

Star Plus/Venus 4.5  
Hi is there any way to ignore/bypass this error and proceed with the dispense operation?

Seeing this error when running a 3rd party tip manufacturer’s provided library/methods. Opening up their .smt file in the method editor I see they are using SPT:PIP\_AspirateFromFixedHeight. Somehow it is not registering the channel usage, so on the subsequent dispense I get this error.

If I disable their SPT:PIP\_AspirateFromFixedHeight and add a 1000ul Channel Aspirate (Single Step) on ML\_STAR, this error does not happen on the dispense.

Any pointer in the right direction would be appreciated. Thanks

---

## [Reply #2] bryank (@bryank)
*Posted: 2024-10-24T16:54:19.653Z*

This error only happens in sim mode, not when running actual instrument

---

## [Reply #3] Pascal Houtzager (@Pascal)
*Posted: 2024-10-28T07:23:15.594Z*

Can you add a trace file here? Trace your channel patterns, sequence and perhaps show a snippet of this smt.

---

## [Reply #4] Gareth Price (@Gareth)
*Posted: 2024-10-28T09:41:03.780Z*

Simulations won’t show a lot of hardware errors like this, which is why simulation works. As Pascal says, a trace file would be helpful here

---
