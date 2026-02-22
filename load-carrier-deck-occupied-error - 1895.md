# Load Carrier -Deck occupied error

- **Topic URL:** https://labautomation.io/t/load-carrier-deck-occupied-error/1895
- **Topic ID:** 1895
- **Total Posts:** 2

---

## [Question #1] Starrif2263 (@Starrif2263)
*Posted: 2023-07-26T16:31:59.262Z*

Hello,  
I am trying to get rid of the prompt that comes up when you are trying to load a carrier but you have overlay multiples carriers on the same position on the deck layout. Physically, nothing is on the deck so worries of anything crashing.  
See error below.  

[![20230726_122738](images/1895_001_c555849514a75aa310599455cf59ecd55b0703ff_2_375x500.jpeg)

20230726\_1227381920×2560 802 KB](images/1895_001_c555849514a75aa310599455cf59ecd55b0703ff_2_375x500.jpeg "20230726_122738")

  
Thanks.

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-07-26T16:56:38.232Z*

[@Starrif2263](/u/starrif2263) - The simplest option is to disable deck check during load steps via system configuration editor.

[![image](images/1895_001_c6a73e998486c98e50bee4f99b5e4be24cfbda41_2_690x473.png)

image1039×713 165 KB](images/1895_001_c6a73e998486c98e50bee4f99b5e4be24cfbda41_2_690x473.png "image")

Alternatively you can use the HSLDev (device) library to remove unneeded labware and carriers from the deck.

[![image](images/1895_002_8ca5524139fe9fb0b8edd1d3f4f44ae0ed39ac86_2_690x234.png)

image1652×562 26.5 KB](images/1895_002_8ca5524139fe9fb0b8edd1d3f4f44ae0ed39ac86_2_690x234.png "image")

Thanks.

-Nick

---
