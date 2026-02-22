# How to make the Hamilton Heater Shaker open wider?

- **Topic URL:** https://labautomation.io/t/how-to-make-the-hamilton-heater-shaker-open-wider/5547
- **Topic ID:** 5547
- **Total Posts:** 2

---

## [Question #1] Ben (@ben)
*Posted: 2025-02-12T20:08:25.705Z*

We have 8 HHS, and all of them open too narrowly to accept a plate. I can manually move the HHS clamp open further, allowing the plate to seat in.

Is there a way to change the open position of the HHS such that the iswap can place labware into it? As it currently stands, our HHS opens too narrowly for a successful iSWAP place operation

---

## [Reply #2] Jason DesRosiers (@JDesRo)
*Posted: 2025-02-13T17:29:11.041Z*

This is a tough one.

I did some testing on a unit I have. I drove the mechanism to it’s limit using the TXLS firmware command and this was the maximum result.

I would set them to open and check this dimension. If it isn’t quite this number you can use the TXLS or TXLS command to drive it to the maximum if the preset locations aren’t opening as much.

It’s not a lot of adjustment but may get you a little more.

Good luck!

[![PXL_20250213_172111051](images/5547_001_50c8cff9f14ee5bdea7746a633a5c518f2ea7fad_2_690x388.jpeg)

PXL\_20250213\_1721110511920×1080 144 KB](images/5547_001_50c8cff9f14ee5bdea7746a633a5c518f2ea7fad_2_690x388.jpeg "PXL_20250213_172111051")

---
