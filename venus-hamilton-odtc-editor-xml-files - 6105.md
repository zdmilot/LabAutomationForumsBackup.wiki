# Venus/Hamilton ODTC Editor & XML Files

- **Topic URL:** https://labautomation.io/t/venus-hamilton-odtc-editor-xml-files/6105
- **Topic ID:** 6105
- **Total Posts:** 6

---

## [Question #1] Mike (@mwm)
*Posted: 2025-05-29T18:14:33.773Z*

Hi,  
I am using the Hamilton/Inheco ODTC and was curious if anyone had any information/documentation on what each parameter is in the editor and how they correlate to the XML file. When entering in a target temperature, the editor seems to set a lid temperature in the XML file. How is this calculated and what is the difference between the lid temp and the plateau temp?

[![Capture100](images/6105_001_067442e654f2fa34d292b5662eb389eee81c202e_2_555x500.jpeg)

Capture1001549×1394 151 KB](images/6105_001_067442e654f2fa34d292b5662eb389eee81c202e_2_555x500.jpeg "Capture100")

---

## [Reply #2] Matt Newsom (@mnewsom)
*Posted: 2025-05-30T14:42:24.876Z*

Thermalcyclers will typically have a heated lid to prevent condensation or evaporation of the liquid in the wells.

The lid temp parameter is what sets this and it’s typically a bit higher than your highest temperature in the method.

The plateau temperature is the temperature that you want the block touching your samples to be and would be whatever you’re looking to cycle around (e.g. 72->98->60 n times or incubate at 25).

I don’t have the ODTC software installed (and it’s been a while since I’ve used it) but IIRC there was a field for setting the lid temperature somewhere when you make your method/initialize the instrument. Sorry I don’t have the documentation handy!

The lid temperature you have is likely the default at initialization.

---

## [Reply #3] Mike (@mwm)
*Posted: 2025-05-30T15:27:28.549Z*

Thaks for the reply. I’m really looking to see if anyone has any documentation on how the software functions. The XML files have ~20 parameters in these configuration files, but in the editor software you can only directly set ~5. I can edit the XML files outside the editor but want to make sure I am staying within device bounds and function. As well as making sure the settings are the same as our manual thermocyclers.

---

## [Reply #4] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-05-30T15:58:43.691Z*

Hi [@mwm](/u/mwm),  
Here is a [link](https://download.hamiltonsupport.com/wl/?id=MgB7RECfImhiIlh16TBjkgJu6cWm6TXI) to download a manual for the Script Editor. It’s a bit outdated, but is the latest version I have available. For a more recent version, I would suggest going through INHECO’s support page to request the latest version of the manual: [Excellent Technical Support for customers](https://www.inheco.com/tech-support.html).

Thank you,  
Dan

---

## [Reply #5] Mike (@mwm)
*Posted: 2025-05-30T17:20:18.056Z*

Thank you!

---

## [Reply #6] Matthew Smith (@MatthewSmith_Hamilton)
*Posted: 2025-06-09T14:38:05.237Z*

Hello,

I would also recommend reaching out to Inheco for the newest version of their script editor. From your image it looks like you are using version 2 of the script editor. Version 3 has a few more perks including being able to visualize what the real temperatures will be in the temperature v time graphs that each of your protocols generates. The real temperatures will include over and undershoots as your ODTC approaches a target temperature.

Matt

---
