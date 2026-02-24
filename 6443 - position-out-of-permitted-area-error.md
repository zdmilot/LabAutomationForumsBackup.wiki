# Position out of permitted area error

- **Topic URL:** https://labautomation.io/t/position-out-of-permitted-area-error/6443
- **Topic ID:** 6443
- **Total Posts:** 4

---

## [Question #1] OftenConfusedProgrammer (@OftenConfusedProgrammer)
*Posted: 2025-08-15T21:30:23.982Z*

Struggling with this hardware error that upon repeat executing, turns into a “Position out of permitted area” error. This is after mixing 985 uL/aspirating 0 uL, and dispensing 0 uL to try to reset the plunger. Upon the following aspiration, I receive this error. I’ve also tried ejecting the tips after the mixing step and picking up a new set of tips, and I still receive this error.

For my liquid class, the aspiration and dispense each have a blowout volume of 10uL and an air transport volume of 5 uL. Thus, I’ve made mixing 985 and any maximum proceeding aspirating which I thought would resolve this issue. I’ve seen the other thread touching on this, but it hasn’t helped me much.

Please help! I’ve been working on this for a while.

(The channels are operating 100% within the x/y boundaries of the deck).

[![image](images/6443_001_eec8c83b8b33c23a6dfafd633cd947c500183cb0.png)

image574×429 7.99 KB](images/6443_001_eec8c83b8b33c23a6dfafd633cd947c500183cb0.png "image")

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-08-15T23:52:59.104Z*

Hi [@OftenConfusedProgrammer](/u/oftenconfusedprogrammer) ,

Can you upload a com trace file from the day your method is throwing this error?

---

## [Reply #3] OftenConfusedProgrammer (@OftenConfusedProgrammer)
*Posted: 2025-08-18T19:18:04.026Z*

[![image](images/6443_001_643b43bcf91f7715f878747853e18e957f1b54ec.png)

image1414×952 21.1 KB](images/6443_001_643b43bcf91f7715f878747853e18e957f1b54ec.png "image")

  
Hi Brandon! Thanks for wriiting back. I can’t upload the full file, but here is the section that threw the error.

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-08-18T19:48:13.676Z*

Hi [@OftenConfusedProgrammer](/u/oftenconfusedprogrammer) ,

Thank you for sending the trace files. I can see that you are encountering step loss errors during your mix in which a repeat is chosen. The problem is that your mix volume is near the max of the channel capacity and when a step loss occurs in Z during an asp/disp/mix the plunger is not reset. This leads to the repeat command trying to mix 985 uL again with the plunger possibly already at 900uL. This is why you get the Position out of permitted area error.

To correct, you need to determine where the channel is stalling and fix/remove the issue. If the tip is stalling against the side of the tube (collar of tip hitting the top of tube) then reteaching may be required. If the tip is bottoming out on the mix, reteaching the Z or adding a higher maximum pipetting height in the container may be required. If you have something in the tube like a swab for example, you may be clipping against that.

---
