# Bottom Recovery Error

- **Topic URL:** https://labautomation.io/t/bottom-recovery-error/4134
- **Topic ID:** 4134
- **Total Posts:** 8

---

## [Question #1] Nat (@Nat)
*Posted: 2024-07-18T13:49:12.731Z*

Hi all,

I am building a plate normalization protocol that uses PLLD liquid level sensing when aspirating from the source plate. We have a problem when any of the channels encounter in **Improper aspiration error**, the **bottom** recovery does not work. So, instead of aspirating from the bottom, it throws off another **improper aspiration error**.

No matter how many times we repeat this, the only way to continue the message without avoiding it is to **exclude** those channels. However, this leads to the destination sequence not being modified accordingly for the skipped source position, leading to improper transfer sequence.

This error appears when there is not enough liquid or there’s no liquid in the wells but, for those cases, we just want to aspirate from the bottom just to be sure. Also CLLD doesn’t resolve this either.

I believe the next step is to use a customized error handling step, but I do not know if that would work if the default error handling does not work either.

Any thoughts or solutions on this?

-Nat

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-07-18T15:08:59.911Z*

Hi [@Nat](/u/nat),

Unless the Aspirate step’s default Error Settings have been modified, the following recovery options should be available during an Improper Aspiration error (image does not include the ‘Cancel’ option which is also available by default):

![image](images/4134_001_b2541afb662bd8f9fa173112f851eb93dcb84f10.png)

As you noted, the Improper Aspiration error occurs when there isn’t enough liquid in the wells, but this requires the MAD (Monitored Air Displacement) functionality be enabled to trigger. This functionality is not turned off when using the ‘Bottom’ recovery, so if the well volume is low/empty then an Improper Aspiration error will occur again. Following the first repeat of this error, the ‘Continue’ error recovery can be used to Dispense the liquid to the proper locations.

If you’d prefer to use the ‘Bottom’ functionality in the way you describe, then you would need to setup customized error handling to ‘Cancel’ out of this Aspirate step and either loop back with different settings or move onto a different Aspirate command.

All that said, based on the information so far it sounds like the wells being low/empty is expected. As such, I would suggest using the ‘Aspirate all’ Aspiration Mode:

![image](images/4134_002_0e7c2bb5343bb800912b209f20330f4fbf3e7e98.png)

This mode turns off liquid level calculations and MAD, effectively skipping the Insufficient Liquid Level and Improper Aspiration errors (Liquid Level errors would still need to be handled using ‘Bottom’ recovery). This mode is used exactly for this situation in which low/empty wells can occur, but drawing the entirety of the remaining volume is the goal.

Thank you,  
Dan

---

## [Reply #3] Nat (@Nat)
*Posted: 2024-07-18T15:25:16.838Z*

Thank you [@DanHartman\_Hamilton](/u/danhartman_hamilton) for the explanation! If the channels were to encounter an **insufficient liquid error** or **liquid level error**, is the MAD functionality turned off when using the **Bottom** recovery? Or will I also get an **improper aspiration error** instead?

-Nat

---

## [Reply #4] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-07-18T15:31:07.052Z*

Only one Error Recovery option will turn off MAD, which is the ‘Available’ recovery. This option is available by default for Insufficient Liquid Level errors, but not Liquid Level errors.

The purpose of ‘Bottom’ is to repeat the Aspiration steps with the *exact* settings as specified in the method (including MAD), except that it occurs at a Fixed Height of 0mm.

---

## [Reply #5] Nat (@Nat)
*Posted: 2024-07-18T15:34:09.518Z*

In that case, I will go with the customized error handling step to aspirate from the bottom (fixed) if any of those three errors occurs. If I run into any specific problems doing so then I will come back to this thread for additional help.

Thank you again!

---

## [Reply #6] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-07-18T15:48:05.935Z*

Apologies if this got lost in my explanation, but if you use the ‘Aspirate all’ Aspiration Mode, then you won’t need customized error handling.

With ‘Aspirate all’, both the **Insufficient Liquid Level** and **Improper Aspiration** errors won’t occur. In the case of a **Liquid Level** error, using ‘Bottom’ recovery won’t receive an **Improper Aspiration** error because MAD is turned off by the ‘Aspirate all’ mode.

---

## [Reply #7] Nat (@Nat)
*Posted: 2024-07-18T16:37:29.190Z*

Oh thank you for the clarification on that as it does provide useful insights! While that will be ideal, I spoke with my colleagues who will be using this protocol and they want to keep records of wells that had little-no liquid in it. After all, it is difficult to spot empty wells in a plate full of non-empty wells, especially when the labware and liquid is transparent ![:sweat_smile:](https://labautomation.io/images/emoji/twitter/sweat_smile.png?v=12 ":sweat_smile:")

In order to keep record, the error needs to occur to extract the specific positions of those empty wells. Otherwise, if I bypass using the **Aspirate All** aspiration mode, then the robot will not know if those wells did encounter such errors to record in our mapping file?

---

## [Reply #8] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-07-18T17:49:09.549Z*

That is correct regarding the mapping file. As such, I will offer one further solution. By adding the ‘ML\_STARLib’ library (a default library) to your method, you can use the ‘AspirationMonitoring\_On/Off’ functions to toggle MAD on and off at given points in your method. This is useful when only specific blocks of pipetting steps need MAD on/off:

[![image](images/4134_001_3f1de9377618ced606430a17031eecbfda2ce640.png)

image912×130 16.8 KB](images/4134_001_3f1de9377618ced606430a17031eecbfda2ce640.png "image")

You can keep the normal Aspiration mode to let Insufficient and Liquid Level errors trigger normally, while avoiding the Improper Aspiration errors.

---
