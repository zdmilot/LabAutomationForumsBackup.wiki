# End aspiration step before the Channels retract

- **Topic URL:** https://labautomation.io/t/end-aspiration-step-before-the-channels-retract/1777
- **Topic ID:** 1777
- **Total Posts:** 13

---

## [Question #1] Devin (@djunk)
*Posted: 2023-06-30T21:31:31.196Z*

Hi,

I am aspirating/dispensing out of small ports in my labware. I need to make a decently tight seal between the pipette head and the ports of the labware to achieve robust aspiration. Because this seal is quite tight, sometimes after aspiration the retract motion lifts the labware (bad). I believe if I could add a slight shake after aspiration and before I retract, I could break this stiction and prevent the lifting behavior. I would like to aspirate, end the aspiration step (before retracting), execute a move command to perform the shake, and execute a move command to return to a safe z-height.

What would be the most elegant way to do this? Will I have to perform all these steps via firmware commands?

Thanks,  
Devin

---

## [Reply #2] Benjamin Wohl (@benjaminwohl)
*Posted: 2023-07-03T12:31:47.170Z*

Hi Devin,

I don’t think that is possible, unless you would program the full aspiration command with individual firmware commands, which I really wouldn’t recommend.

I think you have two options:

1. Use a downholder module that fixates your labware so it is not being pulled upwards
2. Slow down the retract speed to allow the tip to exit the labware

I have worked with pre-slit septums on a Hamilton previously and that required a small clip that prevented the labware from being lifted.

---

## [Reply #3] Devin (@djunk)
*Posted: 2023-07-10T16:14:30.882Z*

Hi Ben,

Thanks for your reply. Is the downholder module you recommend Hamiltons [“PCR Plate Hold-Down” Carrier](https://www.hamiltoncompany.com/automated-liquid-handling/other-robotics/94666-01) ? Are there other modules you recommend? I have not used anything like this in the past.

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-07-10T18:26:11.607Z*

Hi Devin,

If it would be possible to share details or even an image of the particular labware in question, I can help to advise on down holder options as [@benjaminwohl](/u/benjaminwohl) suggested, which is likely the best route to go for this scenario.

Does this labware need to be moved/transported during the run?

Thanks.

-Nick

---

## [Reply #5] Devin (@djunk)
*Posted: 2023-07-10T18:49:52.130Z*

Hi Nick,

I found this [pdf](https://www.vivaproducts.com/downloads/dialyzer-notes-dialyzers-for-automated-buffer-exchange-on-hamilton-microlab-star-2018.pdf) which is an application note on an exetremely similar application. Here are some images of the labware:

[![IMG_9225](images/1777_001_41cb29fda3c7c699b36fd38afcfc67d2111c6e4e_2_666x500.jpeg)

IMG\_92254032×3024 358 KB](images/1777_001_41cb29fda3c7c699b36fd38afcfc67d2111c6e4e_2_666x500.jpeg "IMG_9225")

  

[![IMG_9226](images/1777_002_9dd0ec05cc7d5054b3519327e99dae018fa63d04_2_666x500.jpeg)

IMG\_92264032×3024 348 KB](images/1777_002_9dd0ec05cc7d5054b3519327e99dae018fa63d04_2_666x500.jpeg "IMG_9226")

You can see the small circular ports I aspirate and dispense through. The ports require the tight seal I mentioned in my earlier post. The labware remains stationary. Holding down the labware would be great but contact would need to be made against the outer edges of the dialysis device (white device in the wells of the deep well plate). Any ideas are appreciated!

---

## [Reply #6] Ben (@bp11)
*Posted: 2023-07-10T20:43:29.603Z*

I have used these from Telos: [Hold Down Module - Telos Scientific](https://www.telosscientific.com/imob-2/). I am not sure if they have a deep well module readily available OTS, but may be worth asking

---

## [Reply #7] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-07-10T21:03:32.055Z*

I see. We have a MFX downholder module that may fit your requirements. PN 188313 - often used for Matrix tube racks, but can be used with other SBS formats as long as the total height of the labware is less than 47.1mm. The function is to keep underlying labware pinned in place when tips need to access slim enough containers.

![image](images/1777_001_96ca002de9709d4ca60f0fd33d6ee5d7123db641.jpeg)

The top frame of the holder is made for typical 96 SBS format, so the spacing of the dialysis ports as they are seated in the 48 DWP would need to be compatible or close to compatible with typical 9mm by 9mm SBS 96 format spacing for the ports to be accessible through the surface of the frame. Looking at the your image, this seems probable, but I cannot find a technical drawing to confirm.

The downholder MFX module is fully amenable to walkaway runs if needing to process multiple plates. CO-RE grips (or QCG for VANTAGE) can be used to unlatch and move the top frame, which can be parked in a plate locator, at which point your plates would be transported to/from the processing position underneath. See below for loaded and unloaded on-deck configurations.

[![image](images/1777_002_ca35cee62afd7819480c5e300cb9406d98c69595_2_197x375.png)

image461×876 50.7 KB](images/1777_002_ca35cee62afd7819480c5e300cb9406d98c69595_2_197x375.png "image")

[![image](images/1777_003_0c08f3dff78fffea716a3dcd87cf124f4e5b8bb2_2_209x374.png)

image532×951 62.7 KB](images/1777_003_0c08f3dff78fffea716a3dcd87cf124f4e5b8bb2_2_209x374.png "image")

If you are interested in using this as a solution, reach out to your sales rep and they can help get the ball rolling. If it would help to be pointed in the right direction, let me know and I would be happy to provide contact info. Additionally, if you were willing to ship an unused sample of the labware, Hamilton can confirm that the spacing will work prior to purchasing. Your sales rep can help to facilitate this as well.

Thanks.

-Nick

---

## [Reply #8] Devin (@djunk)
*Posted: 2023-07-10T22:38:03.234Z*

Thank you all for your help! I will reach out to my Hamilton sales rep.

---

## [Reply #9] Devin (@djunk)
*Posted: 2023-07-10T22:50:49.704Z*

[@NickHealy\_Hamilton](/u/nickhealy_hamilton) would you happen to have any further information on this Hamilton/Scienova [technical note](https://www.vivaproducts.com/downloads/dialyzer-notes-dialyzers-for-automated-buffer-exchange-on-hamilton-microlab-star-2018.pdf) ? This note implies they have complete automation of the process. Maybe someone who worked on this project would have some insight into the problem I am facing? Thanks again for the help.

---

## [Reply #10] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-07-11T13:14:22.386Z*

I will follow up with our colleagues in Europe and try to get more information! I will keep you posted!

-Eric

---

## [Reply #11] Devin (@djunk)
*Posted: 2023-07-11T16:12:02.853Z*

Thank you, Eric!

---

## [Reply #12] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-07-11T20:11:10.776Z*

Hi [@djunk](/u/djunk),

We followed up with our colleagues, and while the project referenced by the application note only got as far as the early testing stages, I am able to share some of their findings. To this [link](https://download.hamiltonsupport.com/wl/?id=SHSacPZ57a4frXKDKAY8F3UxVB7E8h3j&path=ED300%20Pipetting.zip&mode=grid) I uploaded the labware definition, liquid class, pipetting parameters, and teach location they used to aspirate from the dialysis wells. There isn’t anything particularly special about the techniques used, but using 1000uL tips served their purposes best, likely due to the larger diameter.

Let me know if you have any questions.

Thank you,  
Dan

---

## [Reply #13] Devin (@djunk)
*Posted: 2023-07-12T16:23:30.205Z*

Hi Dan,

Thank you for this resource.

---
