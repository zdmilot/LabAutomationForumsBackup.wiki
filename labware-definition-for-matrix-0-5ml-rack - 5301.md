# Labware Definition for Matrix 0.5mL rack

- **Topic URL:** https://labautomation.io/t/labware-definition-for-matrix-0-5ml-rack/5301
- **Topic ID:** 5301
- **Total Posts:** 4

---

## [Question #1] bowlineknot (@bowlineknot)
*Posted: 2024-12-26T18:17:14.044Z*

Hi [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) [@NickHealy\_Hamilton](/u/nickhealy_hamilton) ,

Do any of you have the labware definition for Matrix 0.5mL rack? I’m trying to troubleshoot why our labware definition isn’t working. After teaching the labware our tips are still hitting the bottom, and I’m unsure of the provenance of our labware definition.

Thanks in advance!

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-01-02T16:04:00.095Z*

I uploaded a definition to the shared labware folder [here](https://download.hamiltonsupport.com/wl/?id=neIB7ufLbKxbank8kzxSPmWQ5VdO9cHX). Let us know if this works for you!

---

## [Reply #3] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-01-02T16:36:09.760Z*

Hi [@bowlineknot](/u/bowlineknot) ,

Keep in mind, especially if you are transporting the tube rack to different locations on the deck, that tubes will get pushed up on carrier positions that have a container bump. This will lead to the tubes having an artificially higher actual Z height in these locations based on the thickness of the tubes. This happens because the tubes act independently to the tube rack.

Not sure if this applies to your situation.

---

## [Reply #4] bowlineknot (@bowlineknot)
*Posted: 2025-01-03T23:53:26.792Z*

[@BrandonBare\_Hamilton](/u/brandonbare_hamilton) thanks for the info and advise. That’s something I’ll have to watch out for.

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) thanks for providing the labware definition.

It looks like our labware definition matches the file provided. I took a deeper dive and I have to make another version that accounted for the rack base to container base offset. I think I ended up with 2mm.  

[![image](images/5301_001_1f1d6e337b52e8630522a07b96c716192d9981c8_2_690x388.png)

image1920×1080 220 KB](images/5301_001_1f1d6e337b52e8630522a07b96c716192d9981c8_2_690x388.png "image")

The other thing I adjusted was the container definition. The issue seems to have gone away with the adjustments I made.

---
