# Labware properties list?

- **Topic URL:** https://labautomation.io/t/labware-properties-list/5597
- **Topic ID:** 5597
- **Total Posts:** 3

---

## [Question #1] l (@Not-So-EasyBlood)
*Posted: 2025-02-21T22:58:01.009Z*

Hello! I had to make custom labware definitions for a carrier which incluses a .tml, 2 .rck, and 48 .ctr positions, but I am having issues getting the carrier to load with the autoload scanner.

I keep getting the error MlStarReadBarcodeOnPositions property is in the wrong format and I havent found a format that works yet. The Labware in question will only need to read one barcode on the rack, but defining the readable position hasnt worked so far. Is there a reference table of labware properties and their allowable formats available?

---

## [Reply #2] KennyT (@KennyT)
*Posted: 2025-02-24T16:30:23.648Z*

This came up recently for me too! The correct nomenclature that worked was “X=[Label]” where X is the position location of the carrier and “Label” is the name of the position that should map to the Label column in the Template Sites of your .tml file. So for example, say you have a carrier with these labels  
![image](images/5597_001_67097cfc68397a549da333b4885d61000bad2c25.png)

The MlStarReadBarcodeOnPositions property that corresponds to this carrier would be “1=1\_MIDI\_HPTab;3=3\_TipBC;4=4\_TipBC;5=5\_DWP\_HPTab;”. Note that this example carrier has an empty position 2, so the property does not explicitly call out an assignment for X = 2.

Then when calling the Load Carrier step, in the advanced tab, you enter the Label of the labware that you would like to scan at that position:  
![image](images/5597_002_20e4c391962da73f41624e048cb165e9f8cdc728.png)

Hopefully this helps!

---

## [Reply #3] l (@Not-So-EasyBlood)
*Posted: 2025-02-24T16:53:20.524Z*

This is really awesome, I never would have figured that out!

---
