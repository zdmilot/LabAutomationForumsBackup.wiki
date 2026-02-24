# Writing Text File Without Quotations Marks

- **Topic URL:** https://labautomation.io/t/writing-text-file-without-quotations-marks/5633
- **Topic ID:** 5633
- **Total Posts:** 5

---

## [Question #1] automation_viome (@automation_viome)
*Posted: 2025-02-28T17:25:31.323Z*

Hello everyone, I need help figuring out how to write a text file without quotation marks. Our new LIMS system does not accept any punctuation around the sample IDs. Is it possible to create a text file where each sample ID is on its own row without quotation marks? All help is very much appreciated!!  

[![txtfile3](images/5633_001_ed1798edc130c4e76d3ad9ae80295a53862f97ce_2_448x500.png)

txtfile3523×583 47.5 KB](images/5633_001_ed1798edc130c4e76d3ad9ae80295a53862f97ce_2_448x500.png "txtfile3")

  

[![txtfile](images/5633_002_0cba37f9af2528b8365b75ebc13b18fc605d3fe8.png)

txtfile130×922 6.47 KB](images/5633_002_0cba37f9af2528b8365b75ebc13b18fc605d3fe8.png "txtfile")

  

[![txtfile_2](images/5633_003_58a144019ef0d2240863a7524f00bfabd8506511_2_690x174.png)

txtfile\_2951×241 40.6 KB](images/5633_003_58a144019ef0d2240863a7524f00bfabd8506511_2_690x174.png "txtfile_2")

---

## [Reply #2] hoai nguyen (@chips-a-hoai)
*Posted: 2025-02-28T21:59:59.231Z*

How are you adding the sample IDs to the array\_SampleBarcodes? I think you are adding those samples with quotation marks as Venus does not automatically add quotation marks to R/W variables.

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-03-03T14:58:40.418Z*

I uploaded a [Remove Text delimiters library](https://download.hamiltonsupport.com/wl/?id=Ffy2lLtKTlQ18W5WNgF5jphy8Pu7V83e) that should help remove those quotes!

---

## [Reply #4] L001 (@L001)
*Posted: 2025-03-03T22:19:35.150Z*

You can use ASCII to deal with that.

---

## [Reply #5] automation_viome (@automation_viome)
*Posted: 2025-03-06T16:58:36.852Z*

Thank you all for the help!!

---
