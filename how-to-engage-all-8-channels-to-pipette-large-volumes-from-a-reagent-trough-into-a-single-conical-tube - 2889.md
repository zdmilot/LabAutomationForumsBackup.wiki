# How to engage all 8 channels to pipette large volumes from a reagent trough into a single conical tube

- **Topic URL:** https://labautomation.io/t/how-to-engage-all-8-channels-to-pipette-large-volumes-from-a-reagent-trough-into-a-single-conical-tube/2889
- **Topic ID:** 2889
- **Total Posts:** 11

---

## [Question #1] Arslan (@arslan3485)
*Posted: 2024-02-02T17:31:11.895Z*

I am trying to add 40ml into a conical tube from a reagent trough using 1000ul tips. But it only engages a single channel at a time. I am currently looping 40 times. I would like use all 8 channels, and loop it 5 times.

---

## [Reply #2] Brandon (@Brandon)
*Posted: 2024-02-02T17:45:21.982Z*

You would need to create a loop within a loop:

> Loop1 x5  
> aspirate from trough with all 8 channels  
> Loop2 (within loop1) x8  
> assign channel based on Loop2Counter  
> Dispense from assigned channel to Tube  
> Manually count both sequences.

be mindful of dripping during the dispense since liquid will be in the tips and the dispense action takes some time. You can probably set a fixed dispense height above the container opening if you don’t care about accuracy so that the channels will quickly do the dispense without having to enter the container.

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-02-02T17:57:51.131Z*

Your dispense sequence to the tube needs to have 8 positions. Since it is just a single tube, it would be 8 of the same position. This will allow the channels to access them one at a time for the full set of 8 channels.

[![image](images/2889_001_8325994a4bd1f04a1c902ac9714ff73f725eb72f_2_690x360.png)

image1031×539 37.8 KB](images/2889_001_8325994a4bd1f04a1c902ac9714ff73f725eb72f_2_690x360.png "image")

[![image](images/2889_002_df6345cad345594b872bb1512c022e67c1e5462b.png)

image957×356 27.2 KB](images/2889_002_df6345cad345594b872bb1512c022e67c1e5462b.png "image")

---

## [Reply #4] Arslan (@arslan3485)
*Posted: 2024-02-02T18:13:39.643Z*

Thank you Eric and Brandon, this is super helpful.

Eric, How do I make a sequence with 8 of the same position?

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-02-02T18:35:18.357Z*

You can click on the position 8 times or lasso it 8 times. You can confirm how many positions have been added in the view I showed in the above image.

---

## [Reply #6] Filimon Mackenzie Jr (@fbk2111)
*Posted: 2024-02-29T17:17:53.589Z*

Hey Brandon,

what if I wanted to add four different liquids (of different kind and volume) from different location to for example corning 96b well plate from position A1 - 10, and durning the next iteration like jump row B and add it from c1 - 11 and last iteration add one liquid (of different volume and kind and position) and add it only to one well D10. For all I want to change the tip like for example if I am adding buffer into 10 well plates I change tip and add acid, and so on. I would gladly appreciate your help ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #7] Christina (@Christina)
*Posted: 2024-08-21T13:38:34.565Z*

Hi Eric, I’ve had success in the past simply clicking on the sequence 8 times to add 8 of the same position.  
All of a sudden, the software wont let me add any positions by doing this. Am I misremembering how to do it? Is there any other way to add positions without clicking on the image of the sequence?  
Thanks!

---

## [Reply #8] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-08-21T13:46:03.019Z*

Hi [@Christina](/u/christina) ,

Can you confirm your selection tool is set to **Fixed (single) channel**?

![image](images/2889_001_f7d7f75353bc67b73cb9657565cca27b5ce6f862.png)

If you are trying to select tubes or wells that don’t fit within the scheme that the selection tool being used, it won’t allow you to add the positions to the sequence. For example, Head 96 cannot access a sample tube carrier.

---

## [Reply #9] Christina (@Christina)
*Posted: 2024-08-21T15:00:01.167Z*

[![image](images/2889_001_d520394251fb6eb79b293e548d5da517e03df1b2_2_690x399.png)

image1470×852 114 KB](images/2889_001_d520394251fb6eb79b293e548d5da517e03df1b2_2_690x399.png "image")

  
Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) thanks for the reply. I do have the single position selected as shown in the image. Do you see anything else that may be causing this?

---

## [Reply #10] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-08-21T15:24:28.546Z*

Hi [@Christina](/u/christina) ,

For VENUS 4 and below, you need to select **Save** or **Save As…** after clicking the well multiple times.

[![image](images/2889_001_b7f6037f34236b44be5e8a152f5a14e7fc129601_2_690x267.png)

image1525×591 50.2 KB](images/2889_001_b7f6037f34236b44be5e8a152f5a14e7fc129601_2_690x267.png "image")

VENUS 5 and above will automatically save the sequence as you select them.

After you save the sequence, you should be able to see the positions after selecting the sequence and then **Advanced…**

---

## [Reply #11] Christina (@Christina)
*Posted: 2024-08-21T15:30:12.366Z*

Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) that worked! I really appreciate your quick responses and help with the issue.

---
