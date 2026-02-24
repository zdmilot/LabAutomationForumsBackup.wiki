# Hamilton Tilt Module

- **Topic URL:** https://labautomation.io/t/hamilton-tilt-module/798
- **Topic ID:** 798
- **Total Posts:** 14

---

## [Question #1] Ben (@ben)
*Posted: 2022-12-05T22:44:27.011Z*

Has anyone integrated one of the Hamilton tilt modules before?

We are a little confused setting it up: is it intended to plug directly into our STAR via RS232, or do we control it directly over RS232 port on our computer?

We’ve gotten it to work via serial commands directly from our computer. Is this how the integration works for VENUS?

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-12-06T13:45:46.703Z*

Hi Ben,

The RS-232 plugs into the computer. There is a [driver](https://download.hamiltonsupport.com/wl/?id=6gL4fBRLOYMSFHGMHY2CxMqqElZYaMB8) to control it and I uploaded a [simple device test method](https://download.hamiltonsupport.com/wl/?id=0AHETthWdiNfEEkXm0euzaeuaua6omZw) as well.

-Eric

---

## [Reply #3] Luke Witt (@LukeWitt)
*Posted: 2022-12-06T17:34:04.270Z*

Slight aside, the HSLLabwrAccess library has a tilt sub-method for adjusting coordinates on tilted plates in venus, takes a little dialing but easier than busting out SOH-CAH-TOA to figure out where your well bottoms are at.

---

## [Reply #4] Rick Wierenga (@rickwierenga)
*Posted: 2022-12-07T02:38:32.364Z*

Quick follow up question–where would I find the labware definition (.rck and .ctr files) for the tilt module?

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-12-07T13:47:13.650Z*

The tilt module is a carrier, so it would be a .tml definition. You can define it using the [Multiflex Carrier Assistant tool](https://download.hamiltonsupport.com/wl/?id=UByeg0mLRRWpbQCD09K2zJTBtZcLrBIS) depending on how you set it up on the Multiflex base plate along with other modules.

-Eric

---

## [Reply #6] Kalpesh Gupta (@Kalpesh)
*Posted: 2023-01-12T02:22:32.082Z*

Yes we have even 4 on 1 hamilton. Also [@LukeWitt](/u/lukewitt) : u remeber the fun days where u integrated that?

---

## [Reply #7] Luke Witt (@LukeWitt)
*Posted: 2023-01-12T17:40:25.321Z*

Good times! ![:smiley:](https://labautomation.io/images/emoji/twitter/smiley.png?v=12 ":smiley:")

Great little units, a little tricky to get the coordinates right but super useful once they’re up and running!

---

## [Reply #8] UCantBcereus (@UCantBcereus)
*Posted: 2024-03-18T15:35:41.252Z*

Hi All. Sorry to resurrect this old topic, but I do have followup questions about this. First, thank you [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) for posting the driver, that was very helpful to review!

Is there a manual or list of the hardware specifications anywhere? I can see from poking in the help files for the driver that it can tilt 0-10 degrees, and that it can incubate at temperatures ranging from 10C-50C.

Also, is there still a controller box required between the Tilt modules and the PC? That is pictured in the driver that you posted.

Finally, are there different versions of the Tilt Module available (temperature controlled and non temperature controlled)? The driver shows two different versions, of libraries, one that is “TiltModuleAmbientMultiDaisyChained v12” and one that is “DaisyChainedTiltModule v14”. But the Hamitlon website only lists one MFX Tilt Module (Part # 188061APE).

Thanks!

---

## [Reply #9] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-03-18T15:56:20.342Z*

While the driver has functions for temp control, the standard product does not have such functionality. It simply tilts 0-10 degrees.

Yes, you still need a control box.

The version of the driver used in the example method I included should be the “DaisyChainedTiltModule v14” which installs a HSLDaisyChainedTiltModule.hsl library.

Hope this helps!

---

## [Reply #10] jkhales (@jkhales)
*Posted: 2024-06-25T18:53:11.491Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) I have two tilt modules that I am hoping to daisy chain. However there is only room for one of the cables on the control box  

[![img_5232_720](images/798_001_d60bc09c91109c0b21a8fd8d03a1029c1476ae0e_2_375x500.jpeg)

img\_5232\_720540×720 23.4 KB](images/798_001_d60bc09c91109c0b21a8fd8d03a1029c1476ae0e_2_375x500.jpeg "img_5232_720")

  

[![img_5233_720](images/798_002_fd4fec247c8a776fe3e13e9d5582edbb58999822_2_666x500.jpeg)

img\_5233\_720720×540 36.9 KB](images/798_002_fd4fec247c8a776fe3e13e9d5582edbb58999822_2_666x500.jpeg "img_5233_720")

Do I need to

1. buy a different control box (if so, what is the point of ports 1 & 2?)
2. buy a different tilt module
3. get a cable that converts to a lower pin count?

---

## [Reply #11] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-06-25T19:35:32.534Z*

Each module needs its own control box. There is a y-cable that can be used to daisy chain the control boxes so only one communication cable is needed to the system controller (each module would have to be set up with its own ID) but each would still need their own box.

We use the same control box for different modules which may have different connections, hence the different ports. That being said, the box that comes with the module has firmware loaded on for that specific device so they aren’t interchangeable.

---

## [Reply #12] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-06-25T20:36:25.533Z*

Here is a picture that helps explain it better!

[![image](images/798_001_ef59b377b5d6a7979cd6949645f600503d24ec24_2_338x500.jpeg)

image622×920 82.5 KB](images/798_001_ef59b377b5d6a7979cd6949645f600503d24ec24_2_338x500.jpeg "image")

---

## [Reply #13] jkhales (@jkhales)
*Posted: 2024-06-26T21:53:26.031Z*

thank you, very helpful!

---

## [Reply #14] UCantBcereus (@UCantBcereus)
*Posted: 2024-12-02T15:05:04.490Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) One other question here. The power for these control boxes can be plugged into:

![image](images/798_001_b30f7869e7d352721aba8bbaec13a41d53234a07.jpeg)

correct? As long as any other accessories plugged in here do not exceed a total of 12 AMPS?

---
