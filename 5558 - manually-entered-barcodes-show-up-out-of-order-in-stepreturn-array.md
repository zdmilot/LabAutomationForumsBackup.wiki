# Manually entered barcodes show up out of order in stepReturn array

- **Topic URL:** https://labautomation.io/t/manually-entered-barcodes-show-up-out-of-order-in-stepreturn-array/5558
- **Topic ID:** 5558
- **Total Posts:** 3

---

## [Question #1] l (@Not-So-EasyBlood)
*Posted: 2025-02-13T20:56:04.870Z*

We’ve been seeing an issue where sample tubes that are misscanned during the autoload step and manually entered are placed at the beginning of the array regardless of their physical position on the deck, which is written incorrectly to our output file.

Our current sample tracking method works by loading the sample carrier on the autoload, retrieving the scanned barcodes from the step return data, putting the barcodes into an array and then writing that array to a file.

Why do error samples appear out of order and how can I adjust our method to fix this corner-case issue?

[![image](images/5558_001_b7a39462db6c121136aed84a010a93eaa01ac3d1.png)

image838×666 51.9 KB](images/5558_001_b7a39462db6c121136aed84a010a93eaa01ac3d1.png "image")

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-02-13T21:53:10.161Z*

Hi [@Not-So-EasyBlood](/u/not-so-easyblood) ,

This is a common issue that can happen when parsing through the step return value. The reason why the entries are out of order is due to the time the actions happened. The barcode scanning takes place, and then the manual barcode recovery takes place. This puts the barcodes that were manually recovered on top of the list because they happened later in the steps.

Luckily there is a simple solution for your issue. There is a function called **GetPositionFromNum**. Essentially, this will get the new index based on the position you actually want to query. Use its return value for the **num** params on each of the Get functions to correct this issue.

[![image](images/5558_001_7bde56248cc07e80518a109c987460cc68ba7c74_2_690x372.png)

image1301×702 106 KB](images/5558_001_7bde56248cc07e80518a109c987460cc68ba7c74_2_690x372.png "image")

---

## [Reply #3] l (@Not-So-EasyBlood)
*Posted: 2025-02-13T23:57:47.326Z*

Oh wow what a simple solution, thanks for this! Super helpful as always!

---
