# Quad Gripper Error Handling on Vantage

- **Topic URL:** https://labautomation.io/t/quad-gripper-error-handling-on-vantage/2031
- **Topic ID:** 2031
- **Total Posts:** 16

---

## [Question #1] Pavitra Modgil (@pavster)
*Posted: 2023-08-21T21:33:22.408Z*

Hi,

Sometimes when I use the quad grippers on my Vantage system, the grippers will refuse to pick up the labware randomly. I was wondering if anyone knows how have error handling for situations like these? I initially wanted to use the “begin error handling by user” command but the gripper steps do not contain any return values for errors. Anyone have any suggestions for this?

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-08-21T22:02:34.448Z*

[@pavster](/u/pavster) - Do you happen to have any error details or specifics when the QCG get plate step errors? That will make it easier to follow up with better advice.

Thanks.

-Nick

---

## [Reply #3] Kalpesh Gupta (@Kalpesh)
*Posted: 2023-08-22T01:17:05.581Z*

We have some similar problem where the connectors to plate for sensing plate is not working and that cause the problem sometime. Is this something u r facing? We are using some firmware commands to overcome this problem

---

## [Reply #4] Pavitra Modgil (@pavster)
*Posted: 2023-08-22T14:14:08.649Z*

Hi Nick And Kalpesh,

Thanks for replying! For the specific errors, typically, the grippers will pick up the plate and give a “labware was not found” error even though the plate has already been picked up. Also, sometimes it will pick up the plate and then drop it and give a “labware lost during transport” error.

Kalpesh, it seems like we have a similar issue. What firmware commands are you using to combat this?

---

## [Reply #5] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-08-22T15:52:36.916Z*

The ‘labware not found’ error after plate pickup indicates an issue with the labware detection feature of the QCG. This feature relies on tabbed sensing brackets that run down the center of the QCG grip fingers, which use the channel cLLD functionality to detect when a plate is present within the gripper.

For this feature to work as intended it is important that the four CORE adapters (the holes that the channels descend into to grip the QCG) are clean and free of debris. These can be rinsed with isopropanol or ethanol and wiped dry. Additionally, it is important the the sensing side brackets are not bent, and flush to the backs of the fingers when relaxed, with the tab centered and not making contact with the side of either finger. You’ll also want to check that the screws which mount the side bracket to the body of the QCG (and help maintain the connection with the channels for cLLD) are not loose.

![image](images/2031_001_e0fd1392a9479e9c6cf567899e2bf9966f9685af.jpeg)

All that said, as Kalpesh mentioned this feature can be turned off with a firmware command. This will prevent any unwarranted labware detection errors and issues, but will disable the channels from detecting if labware is mishandled during transport. Ultimately the choice to leave it on or off is yours. To turn it off you can use the following firmware command in VoV:

![image](images/2031_002_4a28624ba4f16637837e03871921f335a50b89dc.png)

Command: “####”  
Parameter: “A1AMBLbl0”

This will turn of plate detection permanently, even through instrument powercycles until it is re-enabled. To re-enable, send the following command:

Command: “####”  
Parameter: “A1AMBLbl100”

Regarding plates being dropped or otherwise mishandled during a place plate command, this indicates that the grip parameters are not optimal for the the labware being transported, and/or the labware being gripped may need to have its deck coordinates re-taught. Without seeing the transport myself, I cannot tell you exactly which parameter(s) needs to be fine-tuned, but in addition to checking the deck teaching, you likely need to adjust some combination of grip height, grip width and grip strength in the get plate step.

Hope this helps. Thanks.

-Nick

---

## [Reply #6] Kalpesh Gupta (@Kalpesh)
*Posted: 2023-08-22T17:36:00.580Z*

Hello [@pavster](/u/pavster) ,

if these do not work then go to old school and just bend that metal plate a little bit and then it works for us. Also we tried to put some lab tape and that also make it better.

---

## [Reply #7] Pavitra Modgil (@pavster)
*Posted: 2023-08-22T19:10:03.092Z*

Thank you both for your help! Is there any firmware commands to reduce the sensitivity of the grippers instead of turning off the sensing completely?

---

## [Reply #8] John (@Kastronaut)
*Posted: 2024-01-12T17:05:08.779Z*

I would also love to know if this exists, please and thanks!

---

## [Reply #9] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-01-12T18:00:33.764Z*

Hello,

The firmware command that Nick listed [above](https://forums.pylabrobot.org/t/quad-gripper-error-handling-on-vantage/2031/5?u=danhartman_hamilton) sets a threshold value, so the number following the ‘bl’ parameter can be modified to any integer between 0 and 100. Setting a lower, non-zero value may improve results without disabling detection altogether.

Thank you,  
Dan

---

## [Reply #10] John (@Kastronaut)
*Posted: 2024-01-12T18:50:37.730Z*

I see this now, thanks a lot!

---

## [Reply #11] Yass (@Yass)
*Posted: 2025-06-23T12:12:53.287Z*

Hi, I’m reviving this post. We have a number of Vantages and we notice a tip pickup error when the Hamilton is trying to pick-up the quad grippers. The error is random and will appear after time, we had several maintenances and Hamilton changed the quad grippers, but the error still happens around 10-15% of the time (which is enormous). Have you seen that and do you have a solution ?

---

## [Reply #12] Pavitra Modgil (@pavster)
*Posted: 2025-06-23T12:54:04.309Z*

Hi Yass, I see that issue on my vantage units a lot as well. We had Hamilton take a look at it recently and they recommended a specific way to teach the QCG position by bringing the channel to the center and surface of the QCG. Then they said to subtract 119 from the Z-height shown and that should be the pick-up z-height for the QCG. So, Measured-119 = Z-height of QCG. You can also put error recovery for the channels to repeat the pick-up if they do not successfully pick up the QCG the first time around. Hope this help!

---

## [Reply #13] Yass (@Yass)
*Posted: 2025-06-24T11:49:17.393Z*

Thank you so much. It helps, but he QCG keeps getting in error. We noticed that in happens more often with platforms that migrated to CORE-II, does anyone know if there’s a version of the QCG for CORE-II ?

---

## [Reply #14] John (@Kastronaut)
*Posted: 2025-12-08T17:19:00.113Z*

Bumping this thread again as we get some pretty consistent errors that throw off several Vantages we have. [@DanHartman\_Hamilton](/u/danhartman_hamilton) is there a robustness difference between the Long vs. Short versions? We use the long version of QCGs, but would love to know if that could help our situation.

---

## [Reply #15] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-12-08T17:39:21.053Z*

Hi [@Kastronaut](/u/kastronaut),

There isn’t a robustness difference between the short and long QCGs. The design difference is intended to handle Tip Boxes due to their size. What type of errors are you seeing?

Thank you,  
Dan

---

## [Reply #16] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-12-08T17:40:59.277Z*

Hi [@Yass](/u/yass),

Apologies for the delay. There isn’t a difference in QCG version for CO-RE I vs. CO-RE II. I suggest reaching out to our service department ([RoboticService@hamiltoncompany.com](mailto:RoboticService@hamiltoncompany.com)) to setup a visit so the channels on the VANTAGE can be investigated.

Thank you,  
Dan

---
