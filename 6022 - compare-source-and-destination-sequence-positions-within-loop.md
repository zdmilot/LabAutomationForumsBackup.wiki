# Compare source and destination sequence positions within loop

- **Topic URL:** https://labautomation.io/t/compare-source-and-destination-sequence-positions-within-loop/6022
- **Topic ID:** 6022
- **Total Posts:** 2

---

## [Question #1] cdm (@cdm)
*Posted: 2025-05-12T17:48:16.641Z*

Hi  
I’m looping over two tip sequences (source to pick up tips and destination to eject tips) - to move tips around on deck. The problem is that sometimes the source and destination are the same location and its inefficient to pick and put back in the same location.  
Is there a way to compare the labware and position IDs of those 8 specific positions within a loop prior to the movement - so that if they are identical, i can increment the loop and skip those 8 positions.  

[![Tiploop](images/6022_001_10f8c12b47d61ae54ffb826d4a9f4a6fca01d58d.png)

Tiploop883×182 14.5 KB](images/6022_001_10f8c12b47d61ae54ffb826d4a9f4a6fca01d58d.png "Tiploop")

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-05-12T19:47:21.741Z*

Hi [@cdm](/u/cdm),

The default Library “HSLSeqLib” has functions to retrieve the Labware ID and Position ID at the Current Position of a Sequence:

[![image](images/6022_001_f25e567023308b8061f5ab49eaff853eafda6ba4.png)

image130×131 2.03 KB](images/6022_001_f25e567023308b8061f5ab49eaff853eafda6ba4.png "image")

This can be used in tandem with the SeqIncrement function to move the Current Position forwards/backwards as needed to retrieve the IDs and reset back to the original position.

![{76A0769A-A20C-414A-9A13-308CAC7D57AE}](images/6022_002_7a50eb0d955476988aed7433f0f19f032787208b.png)

Thank you,  
Dan

---
