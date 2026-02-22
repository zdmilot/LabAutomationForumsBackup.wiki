# "Continuous" On-the-fly Dispense on Hamilton STAR

- **Topic URL:** https://labautomation.io/t/continuous-on-the-fly-dispense-on-hamilton-star/1998
- **Topic ID:** 1998
- **Total Posts:** 8

---

## [Question #1] Devin (@djunk)
*Posted: 2023-08-14T23:11:07.040Z*

Hi everyone,

I am working on a method that requires the plating cells onto an agar plate. An ideal plating would have a uniform coating of cell material across the top of agar. Obviously, this is hard to achieve with a pipetting robot. However, I believe if i could dispense a constant stream of material as I moved the head in X, I could achieve something good enough to achieve my goal. I am picturing replicating something [close to this](https://scirobotics.com/petriplater-spiral-plater/). Perhaps I will have ~8 strips of dispensed cell material in my plate.

So my question is, has anyone achieved a continuous “on-the-fly” dispense through Venus. Any tips/leads are appreciated.

Thank you!

---

## [Reply #2] Lianbiao Cheng (@colobe)
*Posted: 2023-08-15T06:44:23.414Z*

Venus have a command “dispense on the fly”. Only move X axis. But dispense contiuous in the well part area. Video link：<https://www.youtube.com/watch?v=I43AJux68v0>

---

## [Reply #3] Devin (@djunk)
*Posted: 2023-08-15T16:22:06.537Z*

Yeah, this is close to what I need, but dispensing continuously is what I am really looking for. I tried defining 1536 plate and hoped that the granularity of wells would affectively achieve a continuous dispense. This did not work great. Maybe I can define one large well and that will allow the head to dispense over a larger X window.

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-08-15T17:15:47.346Z*

Check the following post for more information regarding tips for the DispenseOnTheFly step

<https://forums.pylabrobot.org/t/dispense-on-the-fly/1948/2?u=nickhealy_hamilton>

What type of petris are you using? Round or Omni tray (SBS) style?

-Nick

---

## [Reply #5] Devin (@djunk)
*Posted: 2023-08-15T17:26:41.428Z*

Hi Nick,

I did see your comments in that thread. A peer also supplied me with a nice guide on the “Dialogue: 1000uL Channel Dispense on the Fly”.

I am using Omni Trays with the goal of making the workflow automation friendly. I am imagining make 8 discrete “stroke” of cellular material on the Omni tray if I can get a continuous dispense to work on the STAR. Would it perhaps be possible to use parallel steps (a move and a dispense firmware command) to achieve this?

---

## [Reply #6] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-08-15T21:27:19.945Z*

Ah. I see your issue. Fortunately you will still be able to use the dispense on the fly step to achieve this, and custom firmware commands will not be necessary.

When you use the dispense on the fly step do deliver a dispense shot to multiple wells within the same row, the plunger temporarily stops between well locations as to not deliver liquid to an anticipated sidewall. In your case, you can use dispense on the fly to achieve continuous dispense delivery/plunger movement over the course of the entire plate by defining the Omni tray as a custom 8-well plate.

![image](images/1998_001_f128a9362b1dc88500cc756e9b8cc12b0a81a001.png)

This way each channel delivers a dispense shot in a continuous row, one row per channel, with uninterrupted plunger movement.

Using a jet part liquid class with a dispense rate of 200uL/second, the following step parameters worked as a starting point for your application, dispensing 1mL per channel over the length of the tray.

[![image](images/1998_002_0ad91bef2c0829fcca90b8390830365ed0c8c3f4_2_690x323.png)

image1127×528 120 KB](images/1998_002_0ad91bef2c0829fcca90b8390830365ed0c8c3f4_2_690x323.png "image")

The X speed is critical here. The X speed and dispense rate need to align so that the dispense ends as the channels reach the end of the plate, otherwise errors can be triggered. Also note that the 'Start X-offset parameter is relative to the center of the well (left).

The following link provides a starter labware definition. I don’t have an Omni tray on hand, so this is a generic rck defintion starting point with 8 wells, tailored for this application. You can fine tune to match your specific labware.

[DotF template rck - 8 channels](https://download.hamiltonsupport.com/wl/?id=ZG1RMFDluNU87BFHhnjMEdWfP9KQ2afr)

For your particular application and cell suspension, you will likely need to fine tune dispense rate, X speed and volume. If you need more than 8mL to achieve a sufficient coat, then you may need to perform multiple dispenses per plate.

Hopefully this gets you started on a better track.

-Nick

---

## [Reply #7] Devin (@djunk)
*Posted: 2023-08-15T22:23:24.728Z*

Thanks Nick! This is awesome and what I was looking for. I am going to attempt to modify what you provided to work with 300 uL tips dispensing 50 uL each. I figure I may run into a X velocity cap with such a low volume, but I will make a custom liquid class that dispenses a little slower to buy time for the x travel. I will post update here.

---

## [Reply #8] Devin (@djunk)
*Posted: 2023-08-15T23:26:30.504Z*

I think I have it optimized. Because of my low volume per tip, I can not really achieve a consistent stream for the path length required (a problem I didnt expect), but the results are ok nonetheless. I ended up using a x-speed of 95 mm/s and a long offset of 65 mm to allow for a 40 mm acceleration distance. These setting combined with a slower dispense on the liquid class worked ok.

I will try to use the HHS to sheet out my rows of droplets now haha.

Thank again, Nick!

---
