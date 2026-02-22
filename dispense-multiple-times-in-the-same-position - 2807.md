# Dispense multiple times in the same position

- **Topic URL:** https://labautomation.io/t/dispense-multiple-times-in-the-same-position/2807
- **Topic ID:** 2807
- **Total Posts:** 8

---

## [Question #1] L001 (@L001)
*Posted: 2024-01-20T00:13:04.773Z*

I am trying to create a method less redundant as possible. In order to do so, i am using BuidChannelPattern from STAR Tip Tools and i store different volumes in an array. My code is able to aspirate with no issues despite the warning:

> Microlab® STARlet : 1000ul Channel Aspirate (Single Step) - progress; WARNING: The used array index ‘3’ from array ‘Volumes’ is out of bound. Data from the last available array element (index ‘2’) are used instead; liquid volume will allways be set to ‘0’.

I verified with a wetlab pipette and changed volumes to different extremes. Aspirate is working as intended. However, i need to manually create a polling proccess because each origin has different volumes. The POOLING current available in SMART STEPS (Venus 4) doens’t support [*1] or [*] and Channel Pipette - Simple is not enough. In the worst case scenario, i think i will use POOLING multiple times for each index in the array (e.g [1], [2], [3]…), it’s not pretty but may be functional.  

[![image](images/2807_001_3e650230a3b6860f2016747f77d7a1ab6a0267e1.png)

image472×585 21.6 KB](images/2807_001_3e650230a3b6860f2016747f77d7a1ab6a0267e1.png "image")

Any suggestion?

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-01-22T16:08:28.621Z*

Hi [@L001](/u/l001) ,

The Smart Steps are nice to be able to handle multi part steps as a single command, but this comes with the cost of more complex actions such as array support. Pooling can be accomplished using single steps fairly easily however. See the logic below:

[![image](images/2807_001_a72c0fc7ed04c4e2344f77b997dcb10f4478354b_2_577x500.png)

image920×796 66.3 KB](images/2807_001_a72c0fc7ed04c4e2344f77b997dcb10f4478354b_2_577x500.png "image")

A couple items to keep in mind when using arrays and single positions. You can prevent the array warnings from happening in your trace by appending extra values to the end of the array.

Even though the rest of the channels aren’t being used, Venus needs to set a volume to the non-used channels. By adding 8 extra 0 values to your array, you are guaranteed to have enough index positions to compensate for remainder channels.

![image](images/2807_002_a2a39acf990f3b65dff974a6671f657145b24a4a.png)

When dispensing / aspirating from a single position, you need to have enough positions in the sequence to compensate for all of your channels. A single sequence position would result in a single dispense despite aspirating 5 source positions. Easy way to get around this, is to have your pooling position contain 8 sequence positions. One for each potential channel.

[![image](images/2807_003_87f7ca930db77fe3aa6b38e4b38641f3bb8896be.png)

image697×244 6.15 KB](images/2807_003_87f7ca930db77fe3aa6b38e4b38641f3bb8896be.png "image")

If you are in a VENUS 6 environment, the newer Powersteps option does support this action using arrays. See below:

[![image](images/2807_004_fe122426333161110aa72cfdb90930ae970e2eb6_2_690x474.png)

image1360×936 56.7 KB](images/2807_004_fe122426333161110aa72cfdb90930ae970e2eb6_2_690x474.png "image")

---

## [Reply #3] L001 (@L001)
*Posted: 2024-01-23T16:41:15.881Z*

Thank you Brandon!!! it worked!

Awesome solution.

All the best!

---

## [Reply #4] Nikolay (@Nikolay)
*Posted: 2024-03-04T13:32:09.153Z*

I seem to have an issue with aspirating/dispencing in the same position - but unlike the original enquery, I use the 96-channel head to go through the entire plate at once.

I need to cleanup DNA from the plate using magnitic beads. The screenshot shows some details of the method along with the error message. First, I move beads from the reservoir to the source plate and then try to homogenize the mixture by pipetting up and down a couple of times - and the error message occurs in this loop.

Could anyone advice how to fix this problem please?

[![image](images/2807_001_b188dfec71317bb95c37c0f3aa554b641755bdbf_2_626x500.png)

image1632×1302 351 KB](images/2807_001_b188dfec71317bb95c37c0f3aa554b641755bdbf_2_626x500.png "image")

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-03-04T14:50:58.586Z*

The sequences for CO-RE 96head need to have at least 96 positions in a 96 pattern to process the step. If that all looks good, then I would check each of the commands that reference your source\_plate sequence to make sure that Auto increment is unchecked:

![image](images/2807_001_5bb6a9b1f5c728e94052c994bd7f53adcf5ea1b1.png)

[![image](images/2807_002_07419d5f687801d7626d5d179a4b8a9b8b6d3c90_2_690x275.png)

image1011×403 159 KB](images/2807_002_07419d5f687801d7626d5d179a4b8a9b8b6d3c90_2_690x275.png "image")

---

## [Reply #6] Nikolay (@Nikolay)
*Posted: 2024-03-04T15:25:58.893Z*

thanks [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) . I double checked and found that all aspiration/dispencing steps have auto increment option enabled, so it must be something else. Tried rewriting the method with single steps instead of smart steps but encountered the same problem.

---

## [Reply #7] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-03-04T15:27:20.225Z*

The Auto increment needs to be disabled, not enabled. The use of single, gold, or smart steps would not change the behavior.

---

## [Reply #8] Nikolay (@Nikolay)
*Posted: 2024-03-04T15:30:16.343Z*

appologies [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) , it’s been a long day ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")  
I disabled the auto-increments and now it works as intended - thank you so much!

---
