# Minimize z-move after aspiration

- **Topic URL:** https://labautomation.io/t/minimize-z-move-after-aspiration/2833
- **Topic ID:** 2833
- **Total Posts:** 9

---

## [Question #1] Dominik Buchner (@dominik.b)
*Posted: 2024-01-25T04:57:37.069Z*

Hi there,

Short question: Is there a way to minimize the z-move after and aspiration? I have a pooling method where this would greatly speed up things, but can only find the option in the dispense step.

best  
Dominik

---

## [Reply #2] John (@Kastronaut)
*Posted: 2024-01-25T14:01:21.042Z*

Hi Dominik,

Is this for the head or channels?

If so, STAR Pipetting tools has an “AspirateFromFixedHeight” that allows you to set the travel height that could help you. I am not too sure if this speeds it up much, though.

---

## [Reply #3] Dominik Buchner (@dominik.b)
*Posted: 2024-01-25T14:14:10.108Z*

It is for the channels, I will check this! One has to be really carefull to set it back though, right?

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-01-25T14:57:22.532Z*

Hi [@dominik.b](/u/dominik.b) ,

STAR Pipetting tools performs the aspiration step for you so there is no lingering effects that you need to remember to set back. Keep in mind that you will need to use a standard dispense step using “Drain Tip in Jet Mode”. You can’t use the Pipetting Tools Dispense steps if you are pooling, because they require the positions to be within the same X coordinates and the Y coordinates to be 9 mm below each well. This requirement is to prevent the channels from crashing into the side walls of the plate to move out of the way for the next channel.

![image](images/2833_001_dfc58032a28d8bd1143fc4ac138ae80263c4f1a5.png)

---

## [Reply #5] Dominik Buchner (@dominik.b)
*Posted: 2024-01-25T15:50:58.341Z*

okay, okay, looks like I need to take a look at this ASAP. Just to confirm: My setup is like this:  

[![WhatsApp Bild 2024-01-25 um 16.49.05_0c3daf9f](images/2833_001_cb6057860e14978ff19f2f4b1118502cfd4bf12f_2_498x375.jpeg)

WhatsApp Bild 2024-01-25 um 16.49.05\_0c3daf9f2000×1504 255 KB](images/2833_001_cb6057860e14978ff19f2f4b1118502cfd4bf12f_2_498x375.jpeg "WhatsApp Bild 2024-01-25 um 16.49.05_0c3daf9f")

I have PCR plates sitting on the magnets and have to aspirate from there. Since I can only use 300 uL tips I have to stop the aspiration after 6 columns to do the dispense to a falcon tube and do the remaining 6 columns. Will this work with the tools? I got the method already programmed with regular aspirates, can I simply replace those?

best  
Dominik

---

## [Reply #6] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-01-25T16:54:53.383Z*

[@dominik.b](/u/dominik.b) ,

Ah I see now. I am assuming you are multi-aspirating instead of using single aspiration steps. If this is the case, then I would suggest continuing with the standard aspiration steps that you have implemented. Pipetting Tools assumes single aspiration/dispense use and would lead to additional blowout aspirations between columns. With the MPE and low plate heights, the risk of crashing the channels is quite high as well for unmonitored transfers.

---

## [Reply #7] Dominik Buchner (@dominik.b)
*Posted: 2024-01-25T20:41:50.825Z*

Thanks you for your effort, I’'ll keep it safe ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #8] TonyOrtega51 (@TonyOrtega51)
*Posted: 2024-02-01T03:45:38.934Z*

Increase the swap speed of the liquid class you’re using. Won’t stop it from going up all the way every time but it will make it do it a lot faster. Also turning LLD off will speed it up

---

## [Reply #9] Dominik Buchner (@dominik.b)
*Posted: 2024-02-01T07:26:24.124Z*

Yes I did this, and tbh the minization would only be pure aesthetics. The method is really fast already.

---
