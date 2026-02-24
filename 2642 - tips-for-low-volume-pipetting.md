# Tips for low volume pipetting

- **Topic URL:** https://labautomation.io/t/tips-for-low-volume-pipetting/2642
- **Topic ID:** 2642
- **Total Posts:** 9

---

## [Question #1] Max G (@mgildemeister)
*Posted: 2023-12-20T20:09:13.320Z*

Hi all-

I’m working on a method which will need to stamp 3uL of reagent into an empty PCR plate. I’m using 10uL tips and I’ve tried just about everything I can think of (surface empty, jet empty, side touch, different flow rates etc), but can at best only seem to get liquid into about 10% of the wells.

Does anyone have strategies or recommendations to reliably achieve this sort of transfer?  
Here are the liquid class parameters I’m starting from:  

[![image (1)](images/2642_001_37bebbf07be4f756a74ec16b561e6e8afc593a36.png)

image (1)508×594 15.3 KB](images/2642_001_37bebbf07be4f756a74ec16b561e6e8afc593a36.png "image (1)")

---

## [Reply #2] Nat (@Nat)
*Posted: 2023-12-20T20:15:24.751Z*

Hi [@mgildemeister](/u/mgildemeister)

What is the specific problem(s) you are facing with the transfer? For example, is it not aspirating enough liquid (i.e. you telling the Hamilton to aspirate 3 uL but its only aspirating 1 uL)? Or is it not dispensing properly?

---

## [Reply #3] Max G (@mgildemeister)
*Posted: 2023-12-20T20:33:04.481Z*

The issue is in the dispense step where it’s not actually dispensing into the majority (~90%) of wells. The wells where I have seen it dispense have been accurate enough, and I’ve confirmed that there is liquid in the tips which don’t dispense. The liquid isn’t abnormal in terms of viscosity/volatility.

---

## [Reply #4] Nat (@Nat)
*Posted: 2023-12-20T20:53:14.765Z*

Try using the 50 uL tips if you have them. I have tried using the 10 uL tips in the past to stamp 3 uL of aqueous samples but I kept getting inconsistency in both aspiration and dispensation despite my optimization attempts. However, as soon as I switched to the 50 uL tips, even with the default liquid class parameter, I got much better results.

Another suggestion, if you haven’t done it yet, is to teach the instrument where exactly the bottom (and center of it) of the well is. The labware models provided in the software aren’t always accurate so teach the instrument with the 96-head and the same type of tips you will use. Without much context on your protocol, it is possible that the tips (or some of them) are hitting the bottom of the well, preventing the liquid from dispensing. Once you measure where the bottom of the well is, start by setting the pipetting height at 1 mm.

---

## [Reply #5] Nat (@Nat)
*Posted: 2023-12-20T20:59:09.522Z*

If you haven’t read these yet, I also suggest taking a look at these two links for additional references. ![:slightly_smiling_face:](https://labautomation.io/images/emoji/twitter/slightly_smiling_face.png?v=12 ":slightly_smiling_face:")

<https://forums.pylabrobot.org/t/transfer-robustness-and-real-time-volume-verification/2503>

<https://download.hamiltonsupport.com/wl/?id=yo2vX3DFasVaHntWykak8mdIMQlbvWF3>

---

## [Reply #6] Max G (@mgildemeister)
*Posted: 2023-12-20T21:11:33.481Z*

Thanks!! I’ll look into all of this.

---

## [Reply #7] Nat (@Nat)
*Posted: 2023-12-20T21:14:38.989Z*

Of course! Feel free to ask additional questions. Currently, I am downsizing volumes in my protocols so I could give my two cents when it comes to transferring small volumes.

---

## [Reply #8] Dominik Buchner (@dominik.b)
*Posted: 2023-12-21T06:15:13.120Z*

For me it only worked with enlarging the blowout but then it worked down to 1 uL consistently. With 50 uL tips!

---

## [Reply #9] Daniel Yip (@DanielYip)
*Posted: 2023-12-21T12:02:04.018Z*

It’s always going to be very challenging dispensing low volumes into an empty plate.

Is there a reason why the plate has to be empty? Could you not have a buffer in there first? The buffer will help draw the liquid out from the tip.

---
