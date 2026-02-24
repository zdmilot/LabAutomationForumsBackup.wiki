# Read Barcode Step on Vantage

- **Topic URL:** https://labautomation.io/t/read-barcode-step-on-vantage/1842
- **Topic ID:** 1842
- **Total Posts:** 2

---

## [Question #1] Starrif2263 (@Starrif2263)
*Posted: 2023-07-14T20:19:09.579Z*

Hello Everyone,

Just sharing some potentially valuable info with the community about the Read barcode step on Vantage running VoV. I always found that step very useful when you are taking plate out of the stacker for example and you need to scan their barcode. However, I just learned from [@NickHealy\_Hamilton](/u/nickhealy_hamilton) that the Vantage does not execute this command by default. If you tried it now we have an answer.  
See the error i was getting below.  

[![Screenshot_20230714_114216_Gmail](images/1842_001_8da763e4c2d01d5cc5362cadc03cd1e62c6a3c5f_2_690x310.jpeg)

Screenshot\_20230714\_114216\_Gmail2400×1080 220 KB](images/1842_001_8da763e4c2d01d5cc5362cadc03cd1e62c6a3c5f_2_690x310.jpeg "Screenshot_20230714_114216_Gmail")

However, by using the IDL tool library, it seems that we can achieve the same result on the Vantage. I will test it out in the coming weeks a let you guys know.  
Thanks again [@NickHealy\_Hamilton](/u/nickhealy_hamilton) for that great insight.

---

## [Reply #2] Starrif2263 (@Starrif2263)
*Posted: 2023-07-17T22:08:12.002Z*

Quick update.  
I was able to test the IDL tool lbrary and it works beautifully. The QCG picked the plate and scanned the barcode then returned the plate. Caution, if you have a system with more than 8 channels make sure update the code to use the most front channel. A great solution to the read barcode step on the Vantage.

---
