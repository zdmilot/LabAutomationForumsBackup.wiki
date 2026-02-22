# Issue while creating new labware

- **Topic URL:** https://labautomation.io/t/issue-while-creating-new-labware/1039
- **Topic ID:** 1039
- **Total Posts:** 3

---

## [Question #1] Starrif2263 (@Starrif2263)
*Posted: 2023-02-08T01:42:15.470Z*

Hello,  
I had an interesting experience today while trying to create a labware. I have an half skirt 96well ABI PCR that sit on a holder. When the plate is in the holder, the wells are almost 20mm above the base of the holder. While creating the i set the distance from the base to outer base well to 20mm. However, this value didn’t seem to matter when i placed the labware on the AC carrier. The bottom of my wells were essentially surface of the carrier. I recall using that value in the past and it affected the well bottom z height. Can someone tell me why that value does not change the z-bottom of the well on the lay file?  
Thanks guys,  
Cheers

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-02-08T14:08:58.742Z*

[@Starrif2263](/u/starrif2263) - I would need to see your specific labware definitions for the rack and the template (carrier) to be 100% sure, but I am fairly sure based on your description that the issue is with the site snap settings in the definition of the carrier you are using for your plate.

Open the carrier template definition and advance to the site definition window. Select each site and check their properties. If the snap to site setting is toggled to ‘Locate base of container on template site’ then this would explain what you are observing. For the style of plate/adapter rack combination you are working with, you want to locate the base of the rack to the site - this will snap the labware relative to the bottom of the skirt/adapter, where VENUS will apply the z offset between the base of the adapter and the bottom of the wells.

[![image](images/1039_001_f516428d3c921cc10e64b96e250ade39e1f50478.png)

image949×786 29.7 KB](images/1039_001_f516428d3c921cc10e64b96e250ade39e1f50478.png "image")

-Nick

---

## [Reply #3] Starrif2263 (@Starrif2263)
*Posted: 2023-02-08T18:56:56.545Z*

Hi Nick,  
Top notch ![:ok_hand:](https://labautomation.io/images/emoji/twitter/ok_hand.png?v=12 ":ok_hand:")!  
I never realized that setting was locked on the default carrier. I must have used user defined carrier last time. I followed your suggestion and now the z bottom is changing with the offset in the rack definition.

Thanks a bunch!  
-A

---
