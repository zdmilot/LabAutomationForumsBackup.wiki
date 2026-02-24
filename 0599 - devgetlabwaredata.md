# DevGetLabwareData

- **Topic URL:** https://labautomation.io/t/devgetlabwaredata/599
- **Topic ID:** 599
- **Total Posts:** 3

---

## [Question #1] Gil (@sgils)
*Posted: 2022-10-18T22:08:50.847Z*

Hello All,

Does anybody have any experience playing around with the `DevUtils` library, and specifically with `DevGetLabwareData`?

Trying to get labware dimensions in a method and the function wants a pretty ominous ‘propertyKey’. I wasnt able to figure out what that might be, so here I am. Any ideas?

Thanks!

[![image](images/599_001_2a7c85bcd5852569f30115e9e35574e9668e4cb1.png)

image1261×269 7.75 KB](images/599_001_2a7c85bcd5852569f30115e9e35574e9668e4cb1.png "image")

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-10-18T22:58:58.061Z*

[@sgils](/u/sgils) - That function performs the means of querying the value of a labware property associated with the definition of a labware ID from your deck (rack or template). There are required and default labware properties VENUS uses for performing some typical labware related functions, most commonly for loading and waste behavior of most standard system configurations.

For example, if you select almost any plate carrier on a deck layout and view its properties, you will find several related to how the autoload is required to interact with it for proper carrier loading and barcode scanning of its various sites.

[![image](images/599_001_e1a1ad595281d90d608e02dcaa4ebcbad7688ff7.png)

image510×699 14.4 KB](images/599_001_e1a1ad595281d90d608e02dcaa4ebcbad7688ff7.png "image")

In the above image, one of the labware property keys would be ‘MlStarCarCountOfBCPos’ and its corresponding value would be ‘5’. This defines the number of valid site positions that this carrier supports the retrieval of a barcode. For the ‘DevGetLabwareData’ function, the property key (input) and value (output) are of type string.

In any labware definition you use that is not read-only, you are welcome to add your own optional labware properties for your own programmatic usage. You would use this function to query a known property key from a labware ID and use its value for some downstream purpose.

More documentation regarding labware properties can be found by right clicking any ML\_STAR step and selecting ‘What’s This’, and navigating to the help page in the miscellaneous category.

![image](images/599_002_afb98f548f4d344bc8650b2159c33421dd54509d.png)

[![image](images/599_003_887de1a5f77f354044b83a4946b278bca5587cca_2_690x218.png)

image1385×438 42.2 KB](images/599_003_887de1a5f77f354044b83a4946b278bca5587cca_2_690x218.png "image")

---

## [Reply #3] Gil (@sgils)
*Posted: 2022-10-18T23:08:30.654Z*

[@NickHealy\_Hamilton](/u/nickhealy_hamilton) , Thanks! This is super useful.

---
