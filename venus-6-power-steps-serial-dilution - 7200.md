# Venus 6 : Power Steps (Serial Dilution)

- **Topic URL:** https://labautomation.io/t/venus-6-power-steps-serial-dilution/7200
- **Topic ID:** 7200
- **Total Posts:** 6

---

## [Question #1] Nveen (@naveen)
*Posted: 2026-01-27T21:35:50.454Z*

Hi,

I am using MicroLab Power Steps in Venus 6.2 version. I am stuck at the moment trying the serial dilution power step. Is this dilution limited to only on sample? I have samples (64) in a plate and trying to take each column from sample plate and perform a serial dilution in a separate dilution plate. I added all the samples , diluent and dilution plates as sequence as part of the power step setup. When i run the method it just performs the serial dilution for the first column of samples and ends the method as complete. Am i missing anything? I confirmed that the Auto-increment is enabled for samples. No luck !

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2026-01-28T16:51:56.090Z*

Hi [@naveen](/u/naveen) ,

Sorry to see you are running into this issue. I was able to reproduce this on my end as well. This has been sent to our R&D team for investigation. It appears to be resetting the source sequence back to 1 each time and capping out the sequence for the first column which is why it stops at 1.

I was able to get around this by creating a temporary sequence for the current column before feeding that into the PowerStep and then looping that over the source sequence. See below for my example:

[![image](images/7200_001_3b59983c781287b19298dd3f341004244b972575_2_547x500.png)

image951×869 92.3 KB](images/7200_001_3b59983c781287b19298dd3f341004244b972575_2_547x500.png "image")

---

## [Reply #3] Nveen (@naveen)
*Posted: 2026-02-02T21:30:00.121Z*

[@BrandonBare\_Hamilton](/u/brandonbare_hamilton) Thanks for checking this. I was able to use the work around.  
Question: Is there a way to use different dilution factor for each dilution in the power step for e.g. : use dilution 8 in the first dilution and 9 in the second dilution?  

[![Sample](images/7200_001_5c0b0bc375ebf55aaa4d59ee48c345904bd63c08_2_690x223.png)

Sample1532×496 83.8 KB](images/7200_001_5c0b0bc375ebf55aaa4d59ee48c345904bd63c08_2_690x223.png "Sample")

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2026-02-02T22:25:33.498Z*

Hi [@naveen](/u/naveen) ,

Yes, you can! If you click on the Options button and check the box for *Different volumes for each dilution*, this allows you to type in your individual dilution factors:

[![image](images/7200_001_1f5c6296bb80950854a934f0207a0005ebde6dd4_2_690x471.png)

image1360×929 36.5 KB](images/7200_001_1f5c6296bb80950854a934f0207a0005ebde6dd4_2_690x471.png "image")

[![image](images/7200_002_de0fdf0f80ad637c108178c7d2006d222377476b_2_690x471.png)

image1360×929 51.5 KB](images/7200_002_de0fdf0f80ad637c108178c7d2006d222377476b_2_690x471.png "image")

[![image](images/7200_003_158a41ba264397ec289bf755b2eb67e5fcf75ce6_2_690x471.png)

image1360×929 30.7 KB](images/7200_003_158a41ba264397ec289bf755b2eb67e5fcf75ce6_2_690x471.png "image")

---

## [Reply #5] Nveen (@naveen)
*Posted: 2026-02-11T15:30:20.761Z*

[@BrandonBare\_Hamilton](/u/brandonbare_hamilton) Question: Can a power step handle NTR tips by taking out the empty rack? Is there any provision to include the move within Power steps? Thanks!

---

## [Reply #6] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2026-02-11T16:10:47.496Z*

Hi [@naveen](/u/naveen) ,

Unfortunately, no. Power Steps do not take into account if the tip rack is an FTR or NTR. You would have to handle the removal and ensure enough tips are on the top racks before entering the Power Step.

---
