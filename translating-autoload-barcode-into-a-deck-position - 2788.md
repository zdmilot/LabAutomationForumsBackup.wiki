# Translating autoload barcode into a deck position

- **Topic URL:** https://labautomation.io/t/translating-autoload-barcode-into-a-deck-position/2788
- **Topic ID:** 2788
- **Total Posts:** 3

---

## [Question #1] Galen Miller (@galen.w.miller)
*Posted: 2024-01-17T20:25:26.949Z*

Hello All,

I have a method which reads in a file and then looks for the appropriate barcodes for plate positions. The autoload will pull in the plates and read the barcodes (at least they appear in the .txt file), but when the method goes to pull the samples the program throws an error saying “LabwareId XXXX is invalid for the current deck layout”. Can anyone point me to what I might be missing?

Any help would be greatly appreciated,  
Thanks,  
Galen

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-17T20:56:39.876Z*

Hi Galen,

Welcome to the forum! Have you had a chance to search the forum yet? There are some threads where we’ve covered barcode handling in VENUS (search function works great on Discourse) and we’ve also posted some [example methods](https://download.hamiltonsupport.com/wl/?id=HPkzMIYal1SbIJt0BsoA6y57fKQUfWpX) such as the Barcode Scan and File Comparison, Loading with Barcode Recovery, and the VENUS Programming Challenges. If you look at the Barcode Scan and File Comparison method, it uses barcoded sample tubes as an example, but the approach would work for plates as well. Just need to change the sequences used and change the labware level to 300 (this is explained in the Help file for the command).

![image](images/2788_001_cabbbd2d14a66f10fa867fa241154db920503f1d.png)

If you’re still running into issues, then please upload your method pkg and trace file showing the error to this [Shared Temp](https://download.hamiltonsupport.com/wl/?id=ztUaBHqQBnYresCYx5l1CG5rosE3ToFQ) folder so we can best assist you. Password is Hamilton23.

Thanks,

-Eric

---

## [Reply #3] Galen Miller (@galen.w.miller)
*Posted: 2024-01-18T16:16:25.769Z*

Thanks Eric,

I have looked through the forum a bit, but I will go through it again with those search terms and take you up on the review if I cannot get past it.

Best,

Galen

---
