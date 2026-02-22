# Difficulties optimizing aliquoting PCR master mix

- **Topic URL:** https://labautomation.io/t/difficulties-optimizing-aliquoting-pcr-master-mix/2117
- **Topic ID:** 2117
- **Total Posts:** 4

---

## [Question #1] Ediagnostics (@Ediagnostics)
*Posted: 2023-09-04T08:16:35.816Z*

Hello all,

I am looking for some inspiration in regards to aliquoting a PCR master mix from a Deep Well plate into PCR plates using the MPH96 on a Hamilton Vantage.

The manufacturer is not allowed to disclose detailed information in regards to the composition of the mix, but it is clear that there is at least surfactant in there which is giving me trouble. Supposedly glycerol content is less than 1%.

I have been working on optimizations but it’s challenging to get the variation within specs. I am trying to get the average volume to 13.5µl, the accepted range is 12-15µl

The set up I have currently is as follows:

**Open loop 1 (repeat 12 times)**

- Transport 5 plates to a pipetting position
- Pick up 50µl tips
- Aspirate 13.5µl from Source (Prewet)
- Dispense 13.5µl back into the source

**Open Loop 2(perform repeating single dispense 5 times)**

- Aspirate 13.5µl from source
- Dispense 13.5µl into pipetting position x (1, 2, 3, 4 or 5)

**Close loop 2**

- Eject tips
- Transport plates to rest position

**Close loop 1**

This is repeated for numerous plates.

The liquid classes that have given me the best performance for the prewet and repeating single dispense are as follows:  

[![LC_Prewet](images/2117_001_14254f3b6969c02675ff68f5c86b41eebb0c103f_2_417x500.jpeg)

LC\_Prewet1742×2085 304 KB](images/2117_001_14254f3b6969c02675ff68f5c86b41eebb0c103f_2_417x500.jpeg "LC_Prewet")

  

[![LC_Repeat_Pipetting](images/2117_002_c2d6e38f62eb6ddc13812901850f8b6e89c1e391_2_434x500.jpeg)

LC\_Repeat\_Pipetting1733×1992 295 KB](images/2117_002_c2d6e38f62eb6ddc13812901850f8b6e89c1e391_2_434x500.jpeg "LC_Repeat_Pipetting")

I have been testing with a representative liquid, but after using the actual liquid I have noticed performance is worse (5% vs >10% coefficient of variation). I will have to see if I will be able to test with the real liquid, but even if I can I am not sure what my best options are to proceed.

Another problem is that due to the surfactant bubbles will remain in place, which makes a visual check afterwards difficult, which is an important first check to see if the plate can be used later or not. I have been thinking about using a reverse pipetting technique but am wondering about other peoples’ experiences.

Cheers,  
Ed

---

## [Reply #2] Florian Werner (@Florian)
*Posted: 2023-09-04T08:42:48.422Z*

Hi Ed,  
I am not working with a 96-head, but am also aliquoting PCR Mastermix on a STARlet. I found that a form of reverse-pipetting provided the best results. I settled for aspirating 12µl more than I needed for 18 dispenses of 16µl in a 300 µl tip. The residual volume is discarded.

I always use a set dispensing height without liquid following, that the dispensed liquid will reach during the dispense step to ensure proper transfer. I would thus opt for a surface dispense.

With your settings, the dispense speed slows down to a creep (i.e. the speed is decelerated to meet the stop flow rate). Usually a sudden stop is better to cut off the liquid and overcome adhesion. Air transport volume is quite high. If you don’t need it, which I would estimate you don’t, I would get rid of it. It can be the cause of bubbles, too. If you need it, I would lower the volume - here you are at 10% of your tip volume.

I have no way of measuring the resulting volume besides by eye. Luckily, in a 384 well plate with slightly colored liquid, even minor differences are quite obvious.

---

## [Reply #3] Ediagnostics (@Ediagnostics)
*Posted: 2023-09-05T06:51:52.776Z*

Hey Florian,

Thanks for your excellent input. Unfortunately I cannot use 300µl tips as the PCR plates I use are too narrow, which is why I am using 50µl tips with single dispense (and go back to source each time).

I also use a set dispense height without liquid follow, but with jet empty tip. Is there any difference internally/in the way the machine operates if I change to surface dispense?

Your comment about the dispense speed slowing down is also very correct. I have talked to a Hamilton Application Specialist a while ago because I had trouble understanding how the stop flow rate works, he told me not to worry about it, perhaps because I didn’t give enough context. What I do not understand is, how should I set the stop flow rate, is this dependent on my dispense flow rate? Or is there a certain setting which would work with cutting off the dispense fast?

I will also test reducing air transport volume. If I use reverse pipetting, is air transport volume even recommended?

Regarding measuring the volume, I hope the adjustments will reduce bubbles to make it more easy to spot volume differences.  
Thanks a lot for your input which already gives me a lot of options to try out.

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-09-05T14:09:14.069Z*

[@Ediagnostics](/u/ediagnostics) - I would recommend reviewing the following post, which provides an overview of different techniques to use when reusing tips for dispensing tricky liquids:

<https://forums.pylabrobot.org/t/mixing-and-bubbles-pre-wetting-tip-in-serum-and-associated-problems/1874/3?u=nickhealy_hamilton>

The second portion of this post goes into further detail regarding how surface dispensing into empty labware, as well as reverse pipetting can be used to reuse tips for tricky dispenses. You will likely want to use a small air transport volume in either case.

I would also recommend leafing through the [Hamilton Liquid Handling eBook](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Guides%2FeBook_Liquid%20Handling%20Reference%20Guide_Revision2_Final.pdf&mode=grid), which provides a comprehensive overview on liquid handling techniques (surface vs jet dispensing scenarios, starting on page 35) and liquid class parameters (such as stop back flow rate).

[![image](images/2117_001_8825c43744a2090d320d03eda9aaaef70fd719bc_2_274x500.png)

image444×809 49.2 KB](images/2117_001_8825c43744a2090d320d03eda9aaaef70fd719bc_2_274x500.png "image")

Hope this provides additional help.

-Nick

---
