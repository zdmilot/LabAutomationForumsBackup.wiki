# Remove sequence positions where tubes arent present

- **Topic URL:** https://labautomation.io/t/remove-sequence-positions-where-tubes-arent-present/3357
- **Topic ID:** 3357
- **Total Posts:** 4

---

## [Question #1] corey (@HamiltonBrokeMyBad)
*Posted: 2024-04-03T16:01:10.051Z*

Hello, Im experiencing an issue where during an aspirate/dispense cycle, the hamilton is dispensing into empty carrier positions that dont have tubes. Part of the issue (I think) is that the carrier has inserts to support 15mL tubes that dont quite fit, and I think the inserts are being detected as labware during the loading step and the device accepts those positions as valid ones. Does anybody have a convenient way of removing those positions? Thanks!

---

## [Reply #2] Claire Bryer (@ClaireB)
*Posted: 2024-04-03T16:21:18.182Z*

Remove the inserts (assuming they are removable ones and not a modified carrier) and run the test again to see if it still occurs?

---

## [Reply #3] corey (@HamiltonBrokeMyBad)
*Posted: 2024-04-03T19:39:06.634Z*

I’ve given that a try, but it’s still dispensing into empty/used positions

---

## [Reply #4] Gareth Price (@Gareth)
*Posted: 2024-04-03T20:43:44.756Z*

You need to change the sequence you’re dispensing into…

---
