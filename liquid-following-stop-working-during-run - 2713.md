# Liquid following stop working during run

- **Topic URL:** https://labautomation.io/t/liquid-following-stop-working-during-run/2713
- **Topic ID:** 2713
- **Total Posts:** 13

---

## [Question #1] Nat (@Nat)
*Posted: 2024-01-08T20:28:13.288Z*

Hello everyone,

We are using the 5 x 60 mL reagent trough carrier and the 60 mL reservoirs for one of our protocols. We use liquid level detection and liquid following when aspirating from these reservoirs since the max volume we use fills to the top of the reservoir (73 mL).

The aspirating step runs smoothly until the span-8 needs to aspirate from the reservoir for the third time. On the third and following times the span-8 aspirates, it will detect the liquid and submerge the tips at the defined height but will not liquid follow it, leading to an improper aspiration error due to not being able to aspirate all of the requested volumes at the submerge height.

The issue still occurs regardless if I use capacitive or pressure LLD and high or low sensitivity. It also occurs when the tip is approaching the carrier (indicated by the red arrow when the liquid level is at that height), which I suspect is the cause of the issue since the aspiration steps work fine if the starting volume is below the height of the carrier. I do not know how to bypass this and was wondering if anyone has any ideas?

[![liquid_level](images/2713_001_ffb7c43038b173cc1ac87c9868f71d142618183a_2_240x250.jpeg)

liquid\_level1920×1993 193 KB](images/2713_001_ffb7c43038b173cc1ac87c9868f71d142618183a_2_240x250.jpeg "liquid_level")

Setting a fixed submerge height without liquid following is not feasible since the transfer volume varies for each run, and we currently do not have the budget to get a reagent carrier for bigger reservoirs.

Any help is greatly appreciated,  
Nat

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-08T20:39:59.033Z*

Could you please upload the method pkg and example trace files? They can be uploaded to the [Shared Temp Folder here](https://download.hamiltonsupport.com/wl/?id=ztUaBHqQBnYresCYx5l1CG5rosE3ToFQ). Password is: Hamilton23

---

## [Reply #3] Nat (@Nat)
*Posted: 2024-01-08T21:52:42.119Z*

Hi Eric,

I uploaded the package folder as “playground”, which should override the previous file that was already there. The corresponding trace file is “playground\_**1c9**”. Let me know if you need anything else.

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-08T22:14:22.891Z*

Hi Nat,

I suspect there may be a couple of things going on.

First, I would recommend using a different labware definition which is slightly higher in the z:

[50/60mL Reagent Carrier definition](https://download.hamiltonsupport.com/wl/?id=EdfxCkhpkXP4mbtlBKTgeNiPredx4rjt)

Second, the error that you’re getting is error 80 or improper aspiration error which is a MAD (Monitored Air Displacement) error. So, it’s detecting the liquid using LLD just fine, but generates an error during the aspirate. As you are re-using tips, it is generally recommended to disable MAD as any residual liquid left in the tip could add noise to the pressure signal and inadvertently trigger MAD errors. You can disable MAD locally within the method using the HSLML\_STARLib Aspiration Monitoring Off function:

![image](images/2713_001_a15dfd32c1ce2f0b9b1c85dff2b8beb15e8d9c14.png)

Finally, you will need to have some dead volume in the trough to ensure sufficient liquid is present. At least 1mL or so depending on the liquid for the 50/60mL trough.

I hope this helps!

Thanks,

-Eric

---

## [Reply #5] Nat (@Nat)
*Posted: 2024-01-09T18:39:36.341Z*

Hi Eric,

Thank you for the help, especially providing the correct file for the carrier I was using! Unfortunately, even locally disabling the MAD (regardless if I’m disabling the “Aspiration\_monitoring” of PLLD or CLLD or both), the problem of the liquid following still persists during run. I have tried doing the aliquot steps as single steps instead of a smart step to see if the problem is with the smart step itself.

The liquid following problem did not arise when I transitioned to single steps to do the aliquot. This confirms my suspicion that the smart step could not recognize the local disabling of aspiration monitoring. However, I was using “surface part volume,” which is not the current dispense mode since I am dispensing the reagent into an empty plate. Plus, the dispense speed was much slower than what was defined in the liquid class. It also did not matter if the “Aspiration\_monitoring” disabled or not.

I switched the dispense mode to “jet part volume” but it gave me a hardware error when it was going back to aspirate from the reservoir for the second time. The error it generated was that the max volume was reached and it didn’t matter if the “Aspiration\_monitoring” disabled or not.

I currently do not know how to efficiently program an aliquot step as single steps. Hence, is why I opted for the smart step. If you have any other suggestions on how to make it work with the smart step, then feel free. I am open to using single steps but I’m also running into issues as described above ![:sweat_smile:](https://labautomation.io/images/emoji/twitter/sweat_smile.png?v=12 ":sweat_smile:")

---

## [Reply #6] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-09T19:12:15.683Z*

Hi Nat,

It sounds like there are several issues so it is challenging to disentangle them all without more information on each (method pkg and trace file).

While the library function gives you local control on turning MAD on or off, it is actually toggling the setting globally and would disable it for single steps or smart steps. So if you are still encountering the same error 80 then something else is going on and I would need to see the trace files to confirm.

To program in single steps, you would need one aspirate step picking up the total volume and then multiple dispense steps (or a dispense step in a loop corresponding to # of aliquots).

-Eric

---

## [Reply #7] Nat (@Nat)
*Posted: 2024-01-09T19:35:38.267Z*

Hi Eric,

Thank you for in-depth insights on how the library works regarding to MAD. I provided the new trace file named as “playground\_**7a4**”. I also reuploaded the package file (in case), albeit it’s not much difference other than the addition of the “aspiration\_monitoring” step. In the meantime, I will work on doing the method as single steps and troubleshooting in case using the smart step is no longer an option.

I greatly appreciate your help!

---

## [Reply #8] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-09T19:52:05.621Z*

Hi Nat,

From the trace, it looks like you used the ClotDetectionMonitoring\_1000ulChannel\_Off function (which uses the cLLD sensor) and not the AspirationMonitoring\_1000ulChannel\_Off function which would turn MAD off.

The STAR platform has several similar process controls that use either the capacitive or the pressure sensor.

I would also recommend placing the command after an Initialize step. The smart step includes an initialization so you would have to add an Initialize single step at the beginning of the method.

Thanks,

-Eric

---

## [Reply #9] Nat (@Nat)
*Posted: 2024-01-09T20:36:08.801Z*

Hi Eric,

Apologies for the confusion. I enabled and disabled the wrong functions when running the protocol again to obtain TRC file. I did run the protocol with the AspirationMonitoring\_1000ulChannel\_Off function alongside with the other suggestion you provided, but the liquid following issue still persists. The corresponding TRC file is “playground\_**f0c**” and below is a screenshot of the method.

[![Capture](images/2713_001_8ba2f223e7d6378851380c9672011854fc4df4f5.png)

Capture808×123 12 KB](images/2713_001_8ba2f223e7d6378851380c9672011854fc4df4f5.png "Capture")

Could it be that, because the smart step already have an initialization step, it would restart the MAD back to on? If that is the case then I will resort to single pipetting steps.

---

## [Reply #10] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-09T20:59:46.528Z*

Hi Nat,

The function is a global toggle so I would not expect such behavior. I will follow up with you separately to troubleshoot some more and then post an update to the thread.

-Eric

---

## [Reply #11] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-09T23:31:46.914Z*

So upon further investigation, this was confirmed to be a reported bug that was resolved in VENUS 5 onwards. See link to the [version history](https://download.hamiltonsupport.com/wl/?id=kZ7Hgq7KHiwGLu5zDfi6Ri3NHuo8tYzo) and below for the excerpt.

Using gold or single steps should work without issue.

[![image](images/2713_001_ee8d1123717154a09dd498602d31968a35702eb7.png)

image744×207 17.7 KB](images/2713_001_ee8d1123717154a09dd498602d31968a35702eb7.png "image")

My apologies for the back and forth!

---

## [Reply #12] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-10T15:55:42.953Z*

Here is the logic for how to perform your process using the Gold steps.

[![image](images/2713_001_d5f37d88a4f1127f9330552ea5f0838c35664e9a.png)

image822×515 41.1 KB](images/2713_001_d5f37d88a4f1127f9330552ea5f0838c35664e9a.png "image")

Additional notes:

- Uncheck Auto increment in aspirate
- Add tip sequence to the outside loop over sequence (set it to never for reset)
- Changed inside loop to loop over the destination sequence
- Added a break when inside loop reaches 4
- Removed the reset source sequence from outside loop

---

## [Reply #13] Nat (@Nat)
*Posted: 2024-01-12T15:52:47.907Z*

For those who need to use this method, I want to add (with the help from Eric) that you need to add an additional dispensing step that will dispense the remaining volume to reset the plunger, especially when reusing the same tips. There’s a couple of ways to do it but, in my case, I add an additional step so that span-8 moves to the aspiration source and dispenses the “remaining” volume (air at this point) at a fixed height above the container before it loops back to the next aspiration step.

[![Screen Shot 2024-01-12 at 10.37.17 AM](images/2713_001_d41cb4796761890ff8c1520f15e871b1568b317e_2_690x277.png)

Screen Shot 2024-01-12 at 10.37.17 AM1044×420 166 KB](images/2713_001_d41cb4796761890ff8c1520f15e871b1568b317e_2_690x277.png "Screen Shot 2024-01-12 at 10.37.17 AM")

---
