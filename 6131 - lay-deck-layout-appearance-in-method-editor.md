# .lay deck layout appearance in method editor

- **Topic URL:** https://labautomation.io/t/lay-deck-layout-appearance-in-method-editor/6131
- **Topic ID:** 6131
- **Total Posts:** 7

---

## [Question #1] Wictor  (@WictorGummesson)
*Posted: 2025-06-04T14:29:50.491Z*

Hi,

I just encountered an issue where the deck layout graphic changed dramatically, which also seems to affect the tipcount library when simulating (now the dialog box for picking numbers of tip never appear and the method times out). It looks like the files the visuals are missing or is not loading properly.

I was also looking in another older method today (which never been a problem before).

Lastly I am suspecting my computers update to win 11. I used the computer throughout the day with win 11 but on restart it may have changed. I am not entirely sure on when this issue occurred.

Bit lost on what to do, so hopefully someone has encountered this before and can guide me into the correct direction.

Here are before / after pictures of the deck visuals (not that the deck layout is different, only uploading to show the visual differences):

Before (labware tab):  

[![1.PNG](images/6131_001_529c5500733340e0f36cf7a256d99796b73712c4_2_690x246.jpeg)

1.PNG1571×562 140 KB](images/6131_001_529c5500733340e0f36cf7a256d99796b73712c4_2_690x246.jpeg "1.PNG")

  
After (labware tab):  

[![image](images/6131_002_45ef6098dffadea96363b3bbe6f41409795417e7_2_690x250.png)

image1359×494 122 KB](images/6131_002_45ef6098dffadea96363b3bbe6f41409795417e7_2_690x250.png "image")

  
Before (sequence tab):  

[![2](images/6131_003_4dea276a8a0d42276d87f016e285feac0ad2d011_2_690x244.png)

21519×538 86.4 KB](images/6131_003_4dea276a8a0d42276d87f016e285feac0ad2d011_2_690x244.png "2")

  
After (sequence tab):  

[![image](images/6131_004_04a505cdb8427982ef82b22d53f231bcd7bbc016.png)

image1404×535 8.47 KB](images/6131_004_04a505cdb8427982ef82b22d53f231bcd7bbc016.png "image")

Most annoying is that it affects the ability to get the correct dialogs in simulations.

Thank you.

Edit: Labwaretab–>Sequencetab

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2025-06-04T15:12:59.731Z*

Hi [@WictorGummesson](/u/wictorgummesson) ,

Issues with graphical renderings like this are typically due to an issue or corruption with the DirectX drivers VENUS uses to render deck layouts and the like. However, you also mentioned an upgrade to Windows 11.

Which version of VENUS are you running? Only VENUS 6 is designed to run with OS compatibility for Windows 11. If you are running older software, this is likely the ultimate culprit.

To remedy your graphics issues, I would reinstall DirectX by running the ‘DXSETUP.exe’ installer found in the following zip:

![](images/6131_001_7a001b4c2d7272ed7ed81d03ccfaefa3d8a92e90.png)
[Hamilton](https://download.hamiltonsupport.com/wl/?id=y5ok98QE0ywIAe5c75iUC2x2yCqnRb5L)

### [DirectX90c.zip](https://download.hamiltonsupport.com/wl/?id=y5ok98QE0ywIAe5c75iUC2x2yCqnRb5L)

That said, please understand that if you are running an older version of VENUS on Windows 11 you will likely encounter other issues that are not able to be supported.

Thanks.

-Nick

---

## [Reply #3] Nick Healy (@NickHealy_Hamilton)
*Posted: 2025-06-04T15:16:04.772Z*

I would also double check that your System Settings deck view mode wasn’t also set to 2D

[![image](images/6131_001_7f06458807b09f00b0f10d36b8559854ee5ed203.png)

image645×560 32.7 KB](images/6131_001_7f06458807b09f00b0f10d36b8559854ee5ed203.png "image")

Thanks.

-Nick

---

## [Reply #4] Wictor  (@WictorGummesson)
*Posted: 2025-06-04T15:21:34.152Z*

Hello Nick,

I am running Venus 6.2.0,

I thought the DirectX - track sounded promising, but after your second post i went into system setting and double-checked the Deck View Mode. It was 2D!

Maybe I should have understood that myself, but it has been the “normal” 3D all day so it did not come to mind.

Thank you for the superfast help ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=13 ":slight_smile:")

---

## [Reply #5] Nick Healy (@NickHealy_Hamilton)
*Posted: 2025-06-04T15:28:01.185Z*

No problem! Glad this is working for you now.

-Nick

---

## [Reply #6] BrunchTime (@srs)
*Posted: 2026-01-28T15:44:57.351Z*

is there any way to programmatically adjust the view setting from 2d to 3d? Either a registry key or through an API?

---

## [Reply #7] Alvaro (@AlvaroCuevas_Hamilton)
*Posted: 2026-01-28T16:21:28.349Z*

There´s no exposed function to change this.  
The setting is stored in the registry:

Computer\HKEY\_LOCAL\_MACHINE\SOFTWARE\WOW6432Node\Phoenix\Environment  
UsedGraphicEngine = 0 — 2D view  
UsedGraphicEngine = 1 — 3D view

Beware that the Standard Run Control in VENUS 6 does not support 2D view in the deck/seq edit dialogs. Only use 2D view with the legacy run control.

---
