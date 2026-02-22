# Bubbles during mixing, transport and blowout set to zero

- **Topic URL:** https://labautomation.io/t/bubbles-during-mixing-transport-and-blowout-set-to-zero/2400
- **Topic ID:** 2400
- **Total Posts:** 14

---

## [Question #1] cbcbcbc (@cbcbcbc)
*Posted: 2023-11-06T14:21:02.301Z*

Hi everyone,

I’m mixing a medium that tends to form persistent bubbles. I have a liquid class and pipetting behaviors that are working pretty well, but when I do mixing prior to aspiration there will is some air ejected with the final dispense of the mix cycles. This doesn’t seem to be happening with a particular number of cycles, but rather the last cycle. I’ve set transport and blowout volume to zero, so I’m confused as to where this air is coming from. Is there some secret air that isn’t listed in the liquid class that gets moved? Where else should I be looking?

![image](images/2400_001_ee693b3e0af42110641af65e557394d2cfa797e3.png)

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2023-11-06T15:00:52.262Z*

Hi [@cbcbcbc](/u/cbcbcbc) ,

Your issue could be your mix flow rate itself. Depending on the volume and viscosity of the liquid, the speed may be churning inside the tip. Unlike aspiration and dispenses, mixing does not utilize the settling time parameter which means the volume may not fully finish aspirating before the dispense step starts which could start introducing air that is already inside the tip with the liquid. My suggestion would be to try halfing or quartering the mix flow rate to see if that reduces the bubble formation.

---

## [Reply #3] cbcbcbc (@cbcbcbc)
*Posted: 2023-11-06T16:12:03.520Z*

Thanks [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) -

I’ve tried as you suggested and the bubble persists at 100uL/s, still on the final dispense. Any other suggestions?

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2023-11-06T17:05:33.061Z*

Just to clarify. Final dispense of the mix? Or final dispense on the dispense to your target?

How much volume are you using for the pre-mix and how much volume is inside the source? Are you using 2mm submerge depth? Are you using a mix position greater than 0? Finally is liquid following turned on?

---

## [Reply #5] Martin (@Martin)
*Posted: 2023-11-06T17:50:24.924Z*

I guess the air results from the fact that a minor portion of your liquid sticks to the inside of the tip. Consequently, this liquid is replaced by air during dispense.  
Is it possible in your case to use independent aspiration and dispensation (surface mode) for mixing instead of using the mixing as part of the aspiration single step?  
Then you could aspirate a little more volume than dispensing to perform the mixing procedure.  
For example

Aspirate 520 µl  
Disense 500 µl  
Aspirate 500 µl  
Disense 500 µl  
Aspirate desired volume  
Dispense desired volume

---

## [Reply #6] cbcbcbc (@cbcbcbc)
*Posted: 2023-11-06T18:24:11.201Z*

Continuing the discussion from [Bubbles during mixing, transport and blowout set to zero](https://forums.pylabrobot.org/t/bubbles-during-mixing-transport-and-blowout-set-to-zero/2400/4):

This is final dispense of the mix step, prior to transferring any samples to destination. The pre-mix is set at a percent of the tip capacity (calculated by number of wells to fill from the single source), which for the test I ran this morning means 650uL. Pipetting from the bottom plus an offset, so there’s a comfortable head of liquid over the tip when it’s mixing

---

## [Reply #7] cbcbcbc (@cbcbcbc)
*Posted: 2023-11-06T18:26:56.156Z*

Oh and I should say liquid following is off [@BrandonBare\_Hamilton](/u/brandonbare_hamilton)

---

## [Reply #8] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2023-11-06T19:10:30.885Z*

What is the fixed height from the bottom that you are using? Also for your mix, what is the mix position parameter set to?

![image](images/2400_001_c0bf3d4d6b8fee3a10370cd3a30dc9e8dbdd6915.png)

Does the bubble form using cLLD with 2mm submerge, liquid following, mix position of 0 and also mixing a maximum of 75% of the total volume in the source?

I’m not aware of any system air that is used for mixing purposes, however the properties of the liquid may not help and a pre-mix may need to be avoided to prevent creation of bubbles.

---

## [Reply #9] cbcbcbc (@cbcbcbc)
*Posted: 2023-11-06T19:59:51.805Z*

[@BrandonBare\_Hamilton](/u/brandonbare_hamilton) Here are the mix parameters. Mix speed is still 100uL/s. I’ll note that even at zero there is a comfortable gap between the real bottom of the source (clear 50mL conical) and the tip.

![image](images/2400_001_08b1c96b125edbb76b07c548d7393b0c06e17190.png)

With cLLD, 2mm submerge, etc I still get the bubble. This happens with 5 cycles on the 5th one, and also with 3 cycles on the third one. The medium is essentially DMEM, for what it’s worth, which is a bit goopy but isn’t what I’d call extreme in viscosity.

---

## [Reply #10] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2023-11-06T20:51:33.499Z*

Just to rule it out. Does the bubble form with the same settings but with water?

---

## [Reply #11] cbcbcbc (@cbcbcbc)
*Posted: 2023-11-06T21:41:54.817Z*

No bubbles I could see with these settings, or with the mix speed back up to 500. Which supports the notion of something happening in the tip rather than secret system air. Knowing this can you suggest any other changes?

---

## [Reply #12] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2023-11-06T22:02:26.673Z*

Ok so this confirms we are fighting liquid properties. Since there are no more fine tuning parameters that can be done with the pre-mixing steps, I would suggest utilizing aspiration and dispense steps within a loop to perform your mix. This way more of the parameters are open to you to control the pipetting. [@Martin](/u/martin) 's [suggestion](https://forums.pylabrobot.org/t/bubbles-during-mixing-transport-and-blowout-set-to-zero/2400/5?u=brandonbare_hamilton) to utilize reverse pipetting is good one to try as that will use the liquid inside the tip to prevent further air from escaping. The settling time within the aspiration / dispense steps will also ensure the liquid has time to make it up the tip before it moves on to the dispense.

---

## [Reply #13] cbcbcbc (@cbcbcbc)
*Posted: 2023-11-07T13:16:53.726Z*

Thanks for your help, Brandon & Martin

---

## [Reply #14] cbcbcbc (@cbcbcbc)
*Posted: 2023-11-07T19:49:00.168Z*

For posterity: I added a pre-wet in media prior to mixing/dispensing the samples. Bubbles still form in the media for the first few asp/disp cycles, which is fine because by and large they migrate to the edge of the reservoir, and then no more bubbles appear in subsequent pipettings.

---
