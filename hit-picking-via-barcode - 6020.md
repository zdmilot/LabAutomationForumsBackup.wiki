# Hit picking via Barcode

- **Topic URL:** https://labautomation.io/t/hit-picking-via-barcode/6020
- **Topic ID:** 6020
- **Total Posts:** 5

---

## [Question #1] Hans-Otto (@yunghans)
*Posted: 2025-05-12T15:02:46.877Z*

Hello everyone,

Can someone help with a method which conducts hit picking based on the scannend barcode?

Something like this:  
Variable target sequence (tubes in 32 Carrier tubes) has been loaded and scanned (via User Input and file handling).  
Based on the loaded Target barcodes: find and generate the source sequence (tubes in 24x Carrier).

How can one get this done in an efficient manner?  
My main problem is the day to day Variation Not just in amount but also in the set up. And I would like to handle this efficiently.  
The source and target tubes are on different racks and as well as the barcodes can differ, but the source-target-barcode relation is the only constant, this Information can be stored in a file and is not the challenge.

Thanks in advance!

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-05-12T15:44:40.044Z*

Hi [@yunghans](/u/yunghans) ,

Using [Vector Database Helper](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FVectorDatabaseHelper%20ExampleMethod%20250404.pkg&mode=grid&download=1) you can use the **BuildSequenceFromBarcodes** function to feed an array of barcodes and use the sequence that it outputs.

[![image](images/6020_001_cbacd2b2b79f8044dcad7d3c667468f58ca7d767.png)

image1160×473 17.9 KB](images/6020_001_cbacd2b2b79f8044dcad7d3c667468f58ca7d767.png "image")

This does require all barcodes to be scanned on the deck which can be verified by using the **CheckBarcodes** function.

[![image](images/6020_002_54d8c4589c0f1bb98f3f4ed2393a1fcb30ca26ee.png)

image1157×473 17.1 KB](images/6020_002_54d8c4589c0f1bb98f3f4ed2393a1fcb30ca26ee.png "image")

To build the sequence from a worklist to associate source and target positions can use the **GetContainerFromBarcode** function while reading the worklist that contains both the source and target barcodes. Call this function for each barcode and build the two sequences.

[![image](images/6020_003_eba6f924a38a2335c2f119c68939cead99e69b84.png)

image1160×473 18.6 KB](images/6020_003_eba6f924a38a2335c2f119c68939cead99e69b84.png "image")

---

## [Reply #3] Hans-Otto (@yunghans)
*Posted: 2025-05-12T15:56:39.360Z*

OMG, Thank you so much!!!  
Cant wait to try it tomorrow ![:blush:](https://labautomation.io/images/emoji/twitter/blush.png?v=13 ":blush:")

---

## [Reply #4] Oleksandr (@Oleksandr)
*Posted: 2025-06-07T10:06:51.927Z*

Hello! [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) could you send the link again please? It has an error…  

[![image](images/6020_001_2b7e40fcbe7e678452850f47457c11a2b44c0cac.png)

image432×141 3.25 KB](images/6020_001_2b7e40fcbe7e678452850f47457c11a2b44c0cac.png "image")

---

## [Reply #5] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-06-24T14:09:52.326Z*

Hi [@Oleksandr](/u/oleksandr) ,

The link above is operational again.

![](images/6020_001_1090_2.png) BrandonBare\_Hamilton:

> Using [Vector Database Helper](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FVectorDatabaseHelper%20ExampleMethod%20250404.pkg&mode=grid&download=1) you can use the **BuildSequenceFromBarcodes** function to feed an array of barcodes and use the sequence that it outputs.

---
