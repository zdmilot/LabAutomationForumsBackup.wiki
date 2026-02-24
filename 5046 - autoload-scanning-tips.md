# Autoload Scanning Tips

- **Topic URL:** https://labautomation.io/t/autoload-scanning-tips/5046
- **Topic ID:** 5046
- **Total Posts:** 3

---

## [Question #1] automation_viome (@automation_viome)
*Posted: 2024-11-08T19:07:35.436Z*

Hello everyone, I am running into an issue when the LH is loading the carrier it is not scanning the tips. Even though in the advance step I have it specified to check positions 1, and 2. Any help/advice would be greatly appreciated.

[![Screenshot 2024-11-08 103348](images/5046_001_8413aafe2e738596b795fe707142704e8c4c08eb_2_690x42.png)

Screenshot 2024-11-08 1033481478×90 7.65 KB](images/5046_001_8413aafe2e738596b795fe707142704e8c4c08eb_2_690x42.png "Screenshot 2024-11-08 103348")

  
![Screenshot 2024-11-08 103447](images/5046_002_0a2a37c59d40d400112496269a476e7943632a55.png)  

[![Screenshot 2024-11-08 103512](images/5046_003_c200b3bbd905e30b162d5cd6bf076af439aa7cf3.png)

Screenshot 2024-11-08 103512727×565 24.4 KB](images/5046_003_c200b3bbd905e30b162d5cd6bf076af439aa7cf3.png "Screenshot 2024-11-08 103512")

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-11-08T19:29:20.515Z*

Hi [@automation\_viome](/u/automation_viome) ,

The carrier that you are using does not enable barcode scanning by default. I would recommend swapping the carrier for the TIP\_CAR\_480**BC**\_A00 version.

**TIP\_CAR\_480BC\_A00**  

[![image](images/5046_001_dc5826cfada0b6cab92ad21db4f5fa557bca313c.png)

image721×394 23.6 KB](images/5046_001_dc5826cfada0b6cab92ad21db4f5fa557bca313c.png "image")

**TIP\_CAR\_480\_A00**  
![image](images/5046_002_1c1567060499e120da522a041e176d0e80ab8a6a.png)

The difference is the property **MlStarCarNoReadBarcode** is set to **1** for the non-barcode scanning option. This tells the system that it can load the carrier, but not to scan any barcodes.

---

## [Reply #3] automation_viome (@automation_viome)
*Posted: 2024-11-12T00:18:31.908Z*

THANK YOU!!!

---
