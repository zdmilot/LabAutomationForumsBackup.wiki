# Track lights Vantage with VoV

- **Topic URL:** https://labautomation.io/t/track-lights-vantage-with-vov/1242
- **Topic ID:** 1242
- **Total Posts:** 7

---

## [Question #1] Dominik Buchner (@dominik.b)
*Posted: 2023-03-20T09:42:39.312Z*

Hi there,

is there a library to control the track lights of the Vantage System as there is for the Star? Specifically, I’m looking for a library that takes the track # as input and turns the light on/off/to blinking.

best Dominik

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-03-20T13:19:02.484Z*

[@dominik.b](/u/dominik.b) - This function can be found in the [IDL Tools library](https://download.hamiltonsupport.com/wl/?id=o8LdpqLkqSdOcpUF4sNmFTkotlRpLTj3), which is a custom library that has some extended functions related to the loading device and load tray. Please note that this is a custom library, and not an officially released library from our software group, and as such non-routine support regarding it’s use may be limited.

TRAY\_LightUpTracks is the function you are looking for, and the parameters are pretty straight forward. I believe the author has the selected track light set to blink by default when turning the lights on.  

[![image](images/1242_001_ccf0531327a9465a505605312086b0c2b9a025b9_2_517x276.png)

image1234×660 55.9 KB](images/1242_001_ccf0531327a9465a505605312086b0c2b9a025b9_2_517x276.png "image")

-Nick

---

## [Reply #3] Dominik Buchner (@dominik.b)
*Posted: 2023-03-20T14:07:19.677Z*

Hi Nick,

that’s perfect, thank you so much ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:") Anything I have to look out for when importing this package?

best  
Dominik

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-03-20T14:11:35.618Z*

[@dominik.b](/u/dominik.b) - Check your library folder for a subfolder called ‘Vantage Tools’. If it exists, then delete it or rename it before importing.

When importing be sure to import as ‘recovery’ with overwriting of original Hamilton files unchecked.

-Nick

---

## [Reply #5] Dominik Buchner (@dominik.b)
*Posted: 2023-03-20T14:33:45.841Z*

That was easy ![:heart_eyes:](https://labautomation.io/images/emoji/twitter/heart_eyes.png?v=12 ":heart_eyes:")  
![ezgif.com-optimize](images/1242_001_1d3519117df6c695a0065527fd46e29fdf3f4869.gif)

Thank you ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #6] Michael Vuke (@Michael_Vuke)
*Posted: 2023-03-21T19:54:51.967Z*

On a lighter note, I really want to see someone sync their Vantage to Wizards In Winter now…

[![](images/1242_001_d82ce69b0db1104158938bc7452aad8bab571c7f.jpeg " - YouTube")](https://www.youtube.com/watch?v=pWBjl-jPcVM)

---

## [Reply #7] Me (@luisvillaautomata)
*Posted: 2023-03-21T23:03:59.138Z*

Sounds like a fun Easter egg for Venus 7…

---
