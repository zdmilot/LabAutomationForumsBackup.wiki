# Hamilton MLStar mixing a sample in a well with X and Y offsets

- **Topic URL:** https://labautomation.io/t/hamilton-mlstar-mixing-a-sample-in-a-well-with-x-and-y-offsets/2956
- **Topic ID:** 2956
- **Total Posts:** 2

---

## [Question #1] Maria (@Maria1)
*Posted: 2024-02-12T18:53:09.956Z*

Hello, I have set of samples that need to be extra mixed before sample transfer to another plate. My idea is to mix the sample in the middle of the well, then move +2 mm along Y axis, mix again, move + 2 mmX and -4mm Y and mix again, etc. How do I set X,Y offsets for the steps within the wells on Hamilton ML Star?

---

## [Reply #2] Bradley Bare (@BirdBare)
*Posted: 2024-02-12T20:13:49.652Z*

Why not optimize your mix flow rate in the liquid class to increase turbulence in solution? You will probably achieve the same or better mixing efficiency vs moving around in a well.

Edit: Nonetheless it is possible. You can use the “Move\_Seq” function in the “Virtual\_Labware\_V2” library to move any sequence programmatically in 3D space. Once you move the seq you will re-aspirate / dispense with your mixing cycles set accordingly. Don’t forget to move it back once you are finished!

---
