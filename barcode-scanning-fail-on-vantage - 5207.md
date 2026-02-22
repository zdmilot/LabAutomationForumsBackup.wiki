# Barcode scanning fail on Vantage

- **Topic URL:** https://labautomation.io/t/barcode-scanning-fail-on-vantage/5207
- **Topic ID:** 5207
- **Total Posts:** 2

---

## [Question #1] Nadia  (@kalomorich)
*Posted: 2024-12-05T20:14:28.328Z*

I am trying to scan barcodes (some plates on magnets on deck, others not). After many many tries, I have found that it can only return values in positions 1, 4 and 5 in one carrier and only position 4 on the second carrier. I have tested with and without magnets, with a barcode that I confirmed works. Anyone have any clues what could be happening? The barcode scanner is new, replaced a few weeks ago. TIA! Attached is a snippet of the code.  

[![Screenshot 2024-12-05 at 3.13.46 PM](images/5207_001_50229885405e96453da3cc8c9d56ce3f0c6b4b28_2_690x267.jpeg)

Screenshot 2024-12-05 at 3.13.46 PM1514×586 95.8 KB](images/5207_001_50229885405e96453da3cc8c9d56ce3f0c6b4b28_2_690x267.jpeg "Screenshot 2024-12-05 at 3.13.46 PM")

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-12-05T21:08:31.443Z*

Hi [@kalomorich](/u/kalomorich) ,

Can you confirm that the labware on the positions that are not scanning are snapped on to the carrier? If you hover over the labware, it should show the site that the labware is snapped to.

![image](images/5207_001_c4b683cd9a4f8a1d3353cf353f07b926e56ae477.png)

If the labware is not snapped, you will see the XYZ coordinates instead.

![image](images/5207_002_0f25fd16b3bf294d72b34b799be0e2e48f5eaf47.png)

Sample tracking for barcode scanning will only work if the labware is snapped onto the carrier.

Can you also double check the barcode mask of the labware? If the mask is set to $, this means a barcode is not allowed.

![image](images/5207_003_97c602c5cf790a152f0449f09ba8040a59c70972.png)

Finally, can you double check the positions setting within your Load Carrier step.

![image](images/5207_004_a8c376d39d7f5a74753bfc768d2a05d3d3db6cd4.png)

---
