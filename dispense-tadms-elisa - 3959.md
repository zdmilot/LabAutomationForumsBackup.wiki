# Dispense TADMS (ELISA)

- **Topic URL:** https://labautomation.io/t/dispense-tadms-elisa/3959
- **Topic ID:** 3959
- **Total Posts:** 11

---

## [Question #1] ewanfyffe (@ewanfyffe)
*Posted: 2024-07-08T15:24:26.891Z*

Hi Everyone,

I have been working on an ELISA assay on our Hamiltons and there is a dispense of 50 µL of detection reagent into empty wells of a 96-well plate from 5mm fixed height using 300µL unfiltered tips on the 1000µL channels.  
I have tried the TADM programmers manual, but not found much help there.  
The dispense TADM of this transfer and the liquid class settings are below. I was wondering, is the messiness on the right of the graph something that can be optimised? other than changing the dispense speed i don’t really know what to change that would effect this TADM?

[![image](images/3959_001_adaec1a3d25f2e82c7729f2fb2d3cd1dc9c13b82.png)

image987×850 13 KB](images/3959_001_adaec1a3d25f2e82c7729f2fb2d3cd1dc9c13b82.png "image")

![image](images/3959_002_a373461818b24ad0117ce57be67ffcf2e87d7f3d.png)

I have all the aspirate TADMs looking beautiful, but the dispense TADMs i am having a much tougher time getting to look good.  
Thank you for any help and suggestions,  
Ewan

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-07-08T15:50:32.363Z*

I think the main parts of the dispense curves look very consistent. The variability at the end of the dispense corresponds to the blowout volume of air which is set to 30µL. As there is some residual liquid left in the tip, this behavior is expected. If you set guardbands, then I would just set them to be wider at this section of the curve. The more critical parts are where the liquid is flowing and continues to flow out of the tip.

[![image](images/3959_001_134e5e68434813ca81037c634589ac2da6b66b24_2_594x499.png)

image1034×870 143 KB](images/3959_001_134e5e68434813ca81037c634589ac2da6b66b24_2_594x499.png "image")

---

## [Reply #3] Stefan Golas (@Stefan)
*Posted: 2024-07-08T15:57:15.842Z*

I hope it’s cool that I changed the topic name to include (ELISA) to make it more specific

I love the TADM graphs btw, I’m surprised I don’t see them more often

---

## [Reply #4] ewanfyffe (@ewanfyffe)
*Posted: 2024-07-08T16:02:02.483Z*

This is fantastic, thank you so much Eric. I don’t suppose you have a similar diagram of the aspiration stage as well? Just of reference.  
What differences might you expect to see between a dispense jet and dispense surface TADM graph?

---

## [Reply #5] ewanfyffe (@ewanfyffe)
*Posted: 2024-07-08T16:03:45.325Z*

No problem Stefan, if you can make the topic name more specific, and it helps others find it and help them, then just go for it.

---

## [Reply #6] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-07-08T16:03:50.474Z*

See below for the aspirate pressure profile. You can find these images and more info in the [Liquid Handling reference guide](https://download.hamiltonsupport.com/wl/?id=3K6ze7GFF9olqVKniRfvdofqsVq5tnOm).

[![image](images/3959_001_5d03d99d5970379d008606215800ff3c4337011c_2_588x499.png)

image1024×870 133 KB](images/3959_001_5d03d99d5970379d008606215800ff3c4337011c_2_588x499.png "image")

---

## [Reply #7] John (@Kastronaut)
*Posted: 2024-07-08T18:34:51.811Z*

To pile onto this, I also am surprised…granted I haven’t used them heavily at all ![:smiley:](https://labautomation.io/images/emoji/twitter/smiley.png?v=12 ":smiley:"). Does anybody have any use cases for TADM?

---

## [Reply #8] Stefan Golas (@Stefan)
*Posted: 2024-07-08T19:55:08.633Z*

I think troubleshooting cases like this especially with heterogenous or phase separated mixtures it is an extra set of data in addition to an Artel or eyeballing it

---

## [Reply #9] Yass (@Yass)
*Posted: 2024-07-09T09:46:46.188Z*

[@Kastronaut](/u/kastronaut) One use case we have is to use TADM to separate centrifuged blood-samples based on phases. For us we were interested in keeping the serum portion only and TADM can trigger an error and an automatic recovery once you hit the gel in a microtainer tube.

I know that you can also use TADM to determine what kind of liquid you are pipetting based on previous curves.  
We are also exploring the possibility to use TADM to optimize the liquid classes more easily, but we haven’t got really far with this one.

---

## [Reply #10] Dominik Buchner (@dominik.b)
*Posted: 2024-07-09T10:10:31.241Z*

I sometimes have tubes with peletted tissue and ethanol on top which I need to remove. There TADM works great ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #11] Roooo (@Roooo)
*Posted: 2024-07-22T16:33:30.757Z*

I use for troubleshooting. Can see if a tip got clogged, if it ran out of liquid, ran into some bubbles, or bottomed out and got occluded for examples.

---
