# Get and set liquid tracking speed

- **Topic URL:** https://labautomation.io/t/get-and-set-liquid-tracking-speed/6522
- **Topic ID:** 6522
- **Total Posts:** 6

---

## [Question #1] pud (@pud)
*Posted: 2025-09-02T18:56:08.149Z*

I’m aware of a command that sets speed relative to that which it would have used for given labware. But is there a way to get/set in absolute terms (ideally mm/uL) the speed at which the tips move in Z during aspirate and dispense?

---

## [Reply #2] Kalpesh Gupta (@Kalpesh)
*Posted: 2025-09-04T02:01:01.693Z*

with venus 6, they released a new library for liquid class where you can change that easily.

---

## [Reply #3] pud (@pud)
*Posted: 2025-09-04T13:41:00.891Z*

We’re in 4.5 at the moment, I’m afraid

---

## [Reply #4] Oleksandr (@Oleksandr)
*Posted: 2025-09-04T14:29:18.586Z*

Hello!  
What’s the library name?

---

## [Reply #5] Kalpesh Gupta (@Kalpesh)
*Posted: 2025-09-05T13:55:25.101Z*

LiquidClassLibrary is the name

---

## [Reply #6] Pascal Houtzager (@Pascal)
*Posted: 2025-09-09T09:56:32.976Z*

I think the library is not what [@pud](/u/pud) means.

Reading the question, I presume he is looking into the tip tracking speed. Although you can set it easily with a Venus native (even Venus 4 and 5) I am not aware of a “Get status” variant from this.

To set it, use INSTRUMENT → Misc → Tip Tracking Speed

---
