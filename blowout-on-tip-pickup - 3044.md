# Blowout on tip pickup

- **Topic URL:** https://labautomation.io/t/blowout-on-tip-pickup/3044
- **Topic ID:** 3044
- **Total Posts:** 22

---

## [Question #1] Yass (@Yass)
*Posted: 2024-02-23T12:56:43.295Z*

Hi,

We are starting to use the Grenova washer to wash our Hamilton tips. And while the washing seems to work, we end up having a bit of water volume in the tip.  
Is there a way with Venus (classical or firmware commands) to aspirate air before tip pickup and do a blowout once the tips are picked up to removed any liquid left in it ?

Thanks,

---

## [Reply #2] Brad  M. (@Brad)
*Posted: 2024-02-29T23:45:52.957Z*

If I recall correctly, to do this one needs enable a special tip pickup property on the tip labware.

[![image](images/3044_001_47ca899e6b9da3f59551bd99ef622af6ec6a9a70_2_690x14.png)

image1606×34 21 KB](images/3044_001_47ca899e6b9da3f59551bd99ef622af6ec6a9a70_2_690x14.png "image")

Then you would pick up your tips and then call a dispense blowout step.

---

## [Reply #3] Yass (@Yass)
*Posted: 2024-03-01T07:18:51.697Z*

Thank you,

I will try this today. Do you know if there’s a way to choose the volume ?  
And where did you find that documentation ?

---

## [Reply #4] Brad  M. (@Brad)
*Posted: 2024-03-01T15:20:20.887Z*

The labware properties (screenshot) are in the Programmers Manual. As for the knowledge of how this works, I am not sure if this info is documented anywhere particular but I asked Hamilton a similar question like 7 years ago when I was battling residual volume in tips from tip reuse.

Would love for a Hamilton rep to correct me if I am wrong on how this works

---

## [Reply #5] Yass (@Yass)
*Posted: 2024-03-01T16:18:52.531Z*

Thank you so much,

I forgot that part of the programmer’s manual and it is indeed very useful.

---

## [Reply #6] Kalpesh Gupta (@Kalpesh)
*Posted: 2024-03-07T23:57:39.258Z*

Also u should reach out to Grenova. As they can update the program for u as we do not see anything like this.

---

## [Reply #7] colin wehrhan (@cwehrhan)
*Posted: 2024-05-28T22:41:26.213Z*

Just ran into this exact situation. FYI you can’t use “Jet Empty” liquid classes, use “Jet Part”:

[![image](images/3044_001_4e1de1cd34df783fc4359440b7df97c798dd3446_2_690x457.png)

image883×586 68.3 KB](images/3044_001_4e1de1cd34df783fc4359440b7df97c798dd3446_2_690x457.png "image")

---

## [Reply #8] Francesco  (@Fra)
*Posted: 2024-06-17T09:11:31.926Z*

Hello,  
Have you managed to determine how to select the pre-aspiration air volume?  
I encountered the same issue and attempted to resolve it by enabling the labware properties mentioned. It pre-aspirates an undetermined volume of air before attaching the tip, yet the following problems remain:

- I cannot find a way to select the pre-aspiration volume.
- I am unable to initiate a dispense volume without first performing an aspirate step.
- The pre-aspirated air is not being dispensed.  
  (I also tried aspirating a zero volume with the blow-out tip dispense mode.)

I really appreciate any suggestion  
Thank you!

---

## [Reply #9] Mykle (@NuggetScientific)
*Posted: 2024-06-19T02:28:22.313Z*

The groups I know who used washers let the tips dry for a day or 2 before using.

Keep in mind the tip trays will eventually warp with repeated washes. Warping tip trays are no beuno.

---

## [Reply #10] Nathan Shapiro (@NathanShapiro_JSat)
*Posted: 2024-06-19T17:05:56.623Z*

Did the OP resolve this? I have some insight if needed. The answer is absolutely in the blowout tip / air gap settings in pipetting.

---

## [Reply #11] Francesco  (@Fra)
*Posted: 2024-06-25T08:09:28.092Z*

Personally, I’m not using washer, but I need to pre-aspirate air for another reason. Specifically: Pre-aspirate air (choosing the volume), Tip pick up , dispense air, tip eject.  
Any suggestion would be appreciated

---

## [Reply #12] Nathan Shapiro (@NathanShapiro_JSat)
*Posted: 2024-06-27T18:06:40.925Z*

![](images/3044_001_48.png) Fra:

> Any suggestion would be appreciated

Oh you’re trying to aspirate air BEFORE tip pickup? That might be a challenge…may I ask why?

---

## [Reply #13] Evan (@evwolfson)
*Posted: 2024-06-27T19:29:16.335Z*

This might be something you’d need firmware commands for - I’m not sure if those exist where you could do something like…

```
Aspirate v vol @ z height with n tips
Get tips
Dispense v vol @ z height with n tips
Drop tips
```

You can trick the system to aspirate sans tip pickup by using error handling and empty tip wafers, but I’m not confident that the piston position would be preserved after dropping those fake tips to pick up real tips. Most likely the piston is zeroed after each tip eject.

Maybe something like this? If it works?

```
Get tips @ empty position
Error handling: ignore non-pickup
Aspirate v vol anywhere safe
Eject tips
Get real tips
Dispense v volume @ waste or something
```

---

## [Reply #14] Devin (@djunk)
*Posted: 2024-06-28T23:48:25.811Z*

You can use **‘MlStarIsCoreHeadSpecialTipPickup’** property of the tip rack to pre-aspirate air that is then blown out AFTER picking up the tips. Setting **‘MlStarIsCoreHeadSpecialTipPickup’** = 1 will activate this property.

You can use **‘MlStarIsCoreHeadSpecialTipPickup’** = 2 to pre-aspirate and NOT blow out immediately (so that you can blowout into a waste or something with a dispense command) but I do not recommend using this because there are serious bugs associated with this property. Using “1” is safe though and does not require bug handling.

---

## [Reply #15] Francesco  (@Fra)
*Posted: 2024-07-04T09:32:41.258Z*

unfortunately it doesn’t work because, as you said, the piston is zeroed after each tip eject.

---

## [Reply #16] Francesco  (@Fra)
*Posted: 2024-07-04T09:58:32.823Z*

I realized there are serious bug with “2” !!

This property would ideally meet my requirements: to pre-aspirate without immediate blowout (possibly blowing out into waste or another position via a dispense command). Additionally, after picking up the tip, I want to avoid aspirating extra air, but only blow out the air that was pre-aspirated.

The challenges I encountered with this feature include:

- There’s no option to select a pre-air volume (although this may not be a concern for me).
- I’m compelled to perform a dummy aspiration (volume 0) AFTER picking up the tip, but I observed that the pre-aspirated air doesn’t blow out when using the dispense command.

Could you suggest a specific setting or liquid class that would allow for the blowout of pre-aspirated air?  
I really appreciate your help

---

## [Reply #17] Francesco  (@Fra)
*Posted: 2024-07-04T10:00:01.637Z*

Yes absolutely is a challenge ! I need this for a particular application with phytips.

---

## [Reply #18] Devin (@djunk)
*Posted: 2024-07-17T22:45:58.793Z*

If I understand your use case, you can use **‘MlStarIsCoreHeadSpecialTipPickup’** = 2 to achieve your goal. This property will allow you to:

1. Aspirate air
2. Pickup a tip rack with the assigned property
3. Follow the pickup with a ‘Blowout’ dispense step.

To circumvent the bug associated with this property you will need to follow these steps.

1. Use the ‘*Valueforkeysetforpropertiesoflabware*’ step within the ‘LabwrAccess’ library to change the *‘MlStarIsCoreHeadSpecialTipPickup’* to 2 for the tip rack of interest.
2. Perform your pickup and blowout.,
3. Build in a property “reset” at the end of your method AND on abort. This reset involves again using ‘*Valueforkeysetforpropertiesoflabware*’ to set the ‘MlStarIsCoreHeadSpecialTipPickup’\* to 1, performing a fake tip pickup/eject, then using the library to set ‘MlStarIsCoreHeadSpecialTipPickup’\*\* to 0, then performing yet another fake tip pickup/blow.

You must go from 2 → 1 → 0 to achieve a proper property reset. If you do know perform the reset as outlined and complete/abort your method, ALL pickups will inherit a property of 2. This is not catastrophic but you will probably get “plunger out of bounds errors” and need to powercycle to reset the firmware.

Hope this helps.

---

## [Reply #19] Brad  M. (@Brad)
*Posted: 2024-07-22T20:18:43.811Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) Is this on the VENUS bug fix list?

---

## [Reply #20] Neil (@neilson)
*Posted: 2025-06-19T23:28:29.203Z*

I’ve been using this MlStarIsCoreHeadSpecialTipPickup property and have lately run into an issue where the middle probes do not aspirate after tip pickup, outer edges of the 96 head work better but not great.

This was working fine a couple weeks ago but just started recently. We had service visit recently and they replaced spacer plates, which are supposed to be related but still this issues persists.

Curious if anyone has seen this before and has suggestions?

[![Screenshot 2025-06-19 at 6.25.35 PM](images/3044_001_3cf1015c096b5b257e5f0815f2d080b920f4d002_2_690x320.jpeg)

Screenshot 2025-06-19 at 6.25.35 PM1920×891 187 KB](images/3044_001_3cf1015c096b5b257e5f0815f2d080b920f4d002_2_690x320.jpeg "Screenshot 2025-06-19 at 6.25.35 PM")

---

## [Reply #21] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-06-20T13:08:18.226Z*

Hi [@neilson](/u/neilson) ,

I’m sorry you are running into this issue. Can you please upload a run trace and com trace to the link below:

![](images/3044_001_7a001b4c2d7272ed7ed81d03ccfaefa3d8a92e90.png)
[download.hamiltonsupport.com](https://download.hamiltonsupport.com/wl/?id=PGgZEpfbdQOgijXXhJ4017xG5anQqrje)

### [Hamilton :: The requested file requires a password.](https://download.hamiltonsupport.com/wl/?id=PGgZEpfbdQOgijXXhJ4017xG5anQqrje)

Password: **Hamilton2025**

---

## [Reply #22] Kalpesh Gupta (@Kalpesh)
*Posted: 2025-09-04T01:57:59.758Z*

Hello [@neilson](/u/neilson)

we saw this problem. did u upgraded to venus 6 ? we found out that there are some spacer in head which are 22mm and for some other ones it will beed 20mm spacer in head. talk to your service team rep from hamilton and they can help to replace the spacer and that should solve the problem.

---
