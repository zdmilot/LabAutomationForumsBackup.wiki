# Delay or pause

- **Topic URL:** https://labautomation.io/t/delay-or-pause/3555
- **Topic ID:** 3555
- **Total Posts:** 5

---

## [Question #1] Oleksandr (@Oleksandr)
*Posted: 2024-05-01T12:55:50.384Z*

Hi all!

Is it possible to provide the Delay or Pause before the dispense? I mean when the Head\_96 goes to dispense position and before this…

The reason I ask is that I noticed when Head moves from aspiration position to the dispense position it swings in different directions and cannot stop properly to perform precise dispensing.

---

## [Reply #2] Brad  M. (@Brad)
*Posted: 2024-05-01T15:26:45.118Z*

To accomplish this in my past, I’ve used the move head single step command to move above the sequence I’m pipetting to then used a two second timer to let the head settle down from the move, and then perform my pipetting command with a single or golden step.

---

## [Reply #3] Oleksandr (@Oleksandr)
*Posted: 2024-05-01T16:49:54.284Z*

Sounds great! Could you help with that “two second timer” please?

---

## [Reply #4] Brad  M. (@Brad)
*Posted: 2024-05-01T17:14:02.351Z*

Sure. In General Steps select “Timer: Start” and enter 2 in the Relative Time box  

[![image](images/3555_001_e256edf695160b25e13ffe59daad518559bde229_2_583x500.png)

image1053×903 49 KB](images/3555_001_e256edf695160b25e13ffe59daad518559bde229_2_583x500.png "image")

Then immediately following that step, add a “Timer: Wait For” step. Be sure the Timer Handle is bound to the name of the timer from the Timer:Start step and de-select “Show Timer Display”  

[![image](images/3555_002_7e189e8e9b60fc9bcf46ed66b5f12cf4bfa60e1e_2_690x432.png)

image1192×747 52.2 KB](images/3555_002_7e189e8e9b60fc9bcf46ed66b5f12cf4bfa60e1e_2_690x432.png "image")

Voila! You now have an invisible 2-second timer!

---

## [Reply #5] Oleksandr (@Oleksandr)
*Posted: 2024-05-01T18:52:17.586Z*

Thank you a lot! ![:innocent:](https://labautomation.io/images/emoji/twitter/innocent.png?v=12 ":innocent:") ![:innocent:](https://labautomation.io/images/emoji/twitter/innocent.png?v=12 ":innocent:") ![:innocent:](https://labautomation.io/images/emoji/twitter/innocent.png?v=12 ":innocent:")

---
