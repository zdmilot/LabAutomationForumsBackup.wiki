# Weird behaviour of Tip sequences

- **Topic URL:** https://labautomation.io/t/weird-behaviour-of-tip-sequences/2448
- **Topic ID:** 2448
- **Total Posts:** 5

---

## [Question #1] MichaelSylvester_LXS (@MichaelSylvester_LXS)
*Posted: 2023-11-16T10:55:22.228Z*

Hello there,  
im currently stuck in a Problem with tip sequences.  
For example: We have a 1000µL tip location with its sequence being managed by the system. Now when i place a new 1000µL tip labware somewhere on the deck, the labware gets automatically added to the existing 1000µL tip sequence. Is there any way to stop Venus from doing this? Im using Venus 4.6.

greetings Michael

---

## [Reply #2] Huajiang Wei (@Huajiang)
*Posted: 2023-11-16T11:55:14.219Z*

[![image](images/2448_001_f237040de600e06845fef22307de7160d3369922.png)

image937×245 6.39 KB](images/2448_001_f237040de600e06845fef22307de7160d3369922.png "image")

---

## [Reply #3] MichaelSylvester_LXS (@MichaelSylvester_LXS)
*Posted: 2023-11-16T12:47:30.287Z*

Sadly new tips will still get added to the existing tip sequence.

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2023-11-16T14:57:19.042Z*

Hi [@MichaelSylvester\_LXS](/u/michaelsylvester_lxs) ,

Certain labware such as tips will always create a managed tip sequence like are seeing. However if you want to create your own tip sequence and not use the managed sequence for all tip positions, you just need to create a new sequence and add the tips to it. This will also remove the positions from the managed tip sequence.

[![image](images/2448_001_7be0e4a070d1b2ff5409be029d913db4b0f3b3ef_2_680x500.png)

image1082×795 53 KB](images/2448_001_7be0e4a070d1b2ff5409be029d913db4b0f3b3ef_2_680x500.png "image")

[![image](images/2448_002_7e1e27fd9384fcde4b4648d5ba8b5ee3ffc0774a_2_668x500.png)

image1071×801 45.5 KB](images/2448_002_7e1e27fd9384fcde4b4648d5ba8b5ee3ffc0774a_2_668x500.png "image")

---

## [Reply #5] MichaelSylvester_LXS (@MichaelSylvester_LXS)
*Posted: 2023-12-01T09:33:16.430Z*

Thank you very much. This works. Problem solved ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---
