# Pipetting individual volumes for normalization

- **Topic URL:** https://labautomation.io/t/pipetting-individual-volumes-for-normalization/3766
- **Topic ID:** 3766
- **Total Posts:** 5

---

## [Question #1] NFred (@NFred)
*Posted: 2024-06-04T09:51:13.636Z*

Banging my head on the wall again. I have managed to read normalization volumes from file, have them in an array, but how to get Venus to pipette individual volumes with each channel? Now I have the aspirate step using an ArrayIndex-variable to iterate over the volumes in the array, but currently it moves over the list in “eights”, aspirating the same volume for each column.

Thanks!

---

## [Reply #2] Matt Newsom (@mnewsom)
*Posted: 2024-06-04T12:40:16.558Z*

Under the volume component, did you select “use multiple array values”?

See below:

![image](images/3766_001_a1946d7ce66657efee2c046db0a7674af360ef9a.png)

Then you’ll need a step to increment the index counter in your loop(sounds like you have this):  
![image](images/3766_002_86b6ff8fdca49682039e5ca4f4a53776e2514c05.png)

Hope that helps.

---

## [Reply #3] NFred (@NFred)
*Posted: 2024-06-05T06:04:36.821Z*

Thanks so much ![:raised_hands:](https://labautomation.io/images/emoji/twitter/raised_hands.png?v=12 ":raised_hands:") that solved it! Ah, the endorphin rush of a programming problem solved ![:sweat_smile:](https://labautomation.io/images/emoji/twitter/sweat_smile.png?v=12 ":sweat_smile:")

---

## [Reply #5] donxHam (@donxHam)
*Posted: 2025-04-07T19:08:37.077Z*

I have a (hopefully) simple question. I’m trying to pipette a buffer into different deep wells, but for some positions, no buffer is needed.

I have an array with the volumes to add, the positions where no buffer is needed are marked as “0”. My issue is that the hamilton still picks up a tip even when the volume is zero, and I’d like to avoid that.

Does anyone know how to configure it so that no tip is picked up when the volume is 0?

Thanks !

---

## [Reply #6] Fernando (@FEPrecedeBio)
*Posted: 2025-04-08T14:20:15.801Z*

If you remove the 0 volumes from the array and the 0 volume wells from the plate sequence, it will transfer all the other well and will not pickup tips for the 0 volume wells. You can use the SeqRemoveAt from the HSLSeqLib to remove the wells from the sequence

---
