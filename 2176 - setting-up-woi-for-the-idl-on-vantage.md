# SETTING UP WOI FOR THE IDL ON VANTAGE

- **Topic URL:** https://labautomation.io/t/setting-up-woi-for-the-idl-on-vantage/2176
- **Topic ID:** 2176
- **Total Posts:** 4

---

## [Question #1] Starrif2263 (@Starrif2263)
*Posted: 2023-09-15T17:57:10.055Z*

Hello,  
I am having trouble scanning tips barcode using the IDL on Vantage with venus5. The system is returning a barcode error for tips rack with the correct barcode. I think it might have to do with the settings for window of interest. As anyone played around with the window of interest (WOI)?  
Thanks

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-09-15T20:15:12.264Z*

[@Starrif2263](/u/starrif2263) - Yes, in VENUS 5/VoV rev T and following VANTAGE software builds, it is recommended to use a custom/specified WOI for tip racks on a tip carrier for barcode reading. The parameters I use for tip racks are shown in the example step below:

[![image](images/2176_001_eb940a51b413f0f314f646648b9ecf5118b68e7b_2_517x336.png)

image998×648 106 KB](images/2176_001_eb940a51b413f0f314f646648b9ecf5118b68e7b_2_517x336.png "image")

There is additional help documentation you can access from the step, which goes over the various load step parameters in more detail. Below summarize the default values applied by the step if a custom WOI is not specified.

[![image](images/2176_002_67cfa295500de5ca47c894103a5144ee6f339c92.png)

image1510×390 21 KB](images/2176_002_67cfa295500de5ca47c894103a5144ee6f339c92.png "image")

Hope this helps! Thanks.

-Nick

---

## [Reply #3] Starrif2263 (@Starrif2263)
*Posted: 2023-09-16T02:26:37.444Z*

Thanks [@NickHealy\_Hamilton](/u/nickhealy_hamilton) much appreciated as always, this is super helpful. The help document describes the parameters well. However, my recommendation would be to incorporate examples to provide good starting point. I definitely would have never guessed the z value you provided.  
Thank for pointing me in the right direction.

---

## [Reply #4] Starrif2263 (@Starrif2263)
*Posted: 2023-09-26T17:49:21.571Z*

Hi Community,  
Just sharing that the settings provided by [@NickHealy\_Hamilton](/u/nickhealy_hamilton) worked beautifully. Thanks again Nick. Also, for anyone trying to scan plate of the portrait carrier (PLT\_CAR\_P3AC) using the new IDL (cognex), changing the raster width to 1400 worked well for me.  

[![20230926_134727](images/2176_001_d836e996e1b2f9d2970854187976a7485d88894a_2_375x500.jpeg)

20230926\_1347271920×2560 494 KB](images/2176_001_d836e996e1b2f9d2970854187976a7485d88894a_2_375x500.jpeg "20230926_134727")

---
