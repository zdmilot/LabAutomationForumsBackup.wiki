# Labware: APE carrier and RGT Carrier

- **Topic URL:** https://labautomation.io/t/labware-ape-carrier-and-rgt-carrier/2130
- **Topic ID:** 2130
- **Total Posts:** 12

---

## [Question #1] LabRx (@LabRx)
*Posted: 2023-09-07T21:21:21.192Z*

Hi all,  
I can’t find these carriers (APE\_carrier with 5 DWP module\_APER3871) and RGT\_Car5X50J RR202521) in the labware tab for venus 4. I’m new to this. Any help is appreciated.

Thanks

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-09-07T21:32:59.304Z*

Hi LabRx,

I’ve posted some tools and libraries on the repository [here](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2).

- [Reagent Carrier 50mL Labware Definition](https://download.hamiltonsupport.com/wl/?id=HBKkwRoxBAKOVEl8dfLq65m5ZABzUanf)
- APE carrier with DWP modules - use the [Multiflex Carrier Assistant](https://download.hamiltonsupport.com/wl/?id=UByeg0mLRRWpbQCD09K2zJTBtZcLrBIS) to build the carrier definition

I hope this helps!

-Eric

---

## [Reply #3] Nat (@Nat)
*Posted: 2024-11-21T16:38:02.393Z*

Apologies for bumping this up a year later [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) ![:sweat_smile:](https://labautomation.io/images/emoji/twitter/sweat_smile.png?v=12 ":sweat_smile:")

I am not sure if I am missing something but how do I use the Multiflex Carrier Assistant? I downloaded it and see that there’s additional files in the LabWare folder but I am not sure how to utilize the .x and .jpg files. I read elsewhere that there is a GUI but I cannot find said GUI?

Any help is appreciated,

-Nat

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-11-21T16:49:23.427Z*

There should be a desktop shortcut that’s created, but if not, then please check the Hamilton\Bin folder for an application called: LabwareAssistant3D.exe. That is the MultiFlex Carrier Assistant UI that you can use to build Multiflex carriers.

Please note that in VENUS 6, the this functionality is built in to the new Labware Editor so you don’t need to run a separate installer.

---

## [Reply #5] Nat (@Nat)
*Posted: 2024-11-21T17:42:38.035Z*

Thank you! Works like a charm ![:smile:](https://labautomation.io/images/emoji/twitter/smile.png?v=12 ":smile:") It did not create a desktop shortcut and the name of the application was different than I expected, so I couldn’t pinpoint it lol

---

## [Reply #6] noname (@noname)
*Posted: 2024-12-19T14:01:49.506Z*

Hello here, first time poster.

Tangentally related Eric, do you happen to have a labware definition for a Thermo Fisher Microamp Enduraplate (a half skirted PCR plate). I reached out to Hamilton and they were able to give me the dimensions of the plate as well so if there is also a tool on the Venus 4 software I may be able to recreate the labware myself.

Thanks

---

## [Reply #7] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-12-19T15:01:55.349Z*

Hello,

I uploaded the definition to the Labware folder - see [here](https://download.hamiltonsupport.com/wl/?id=rr2CGdg9M6z3TV2gv8ZtX8GJYb9Tu3s8) for a direct link. It’s an older definition but should at the very least serve as a good starting point.

All versions of VENUS have a Labware Editor that allows one to create and modify labware definitions. The programmer’s manual has a section on defining labware.

I hope this helps!

Eric

---

## [Reply #8] noname (@noname)
*Posted: 2024-12-19T15:32:48.917Z*

Hi Eric,

Thanks for this! We are waiting for the MFX PCR module to be shipped to us, but the tools that are here will help when we create the carrier. I’m reviewing the manual now so that we can make adjustments as necessary to the labware that you’ve provided.

---

## [Reply #9] Paul Gabriel (@LiquidHandlerler)
*Posted: 2025-08-28T15:53:59.869Z*

I’m trying to use the Labware Editor to create new MultiFlex Carrier definitions on my laptop but am unable to do so. I’m currently running VENUS 6.3.1.1147 on my laptop. I navigate to System Tools > Labware Editor > Create New Labware > Microlab STAR/VANTAGE > Multiflex Carrier > 5 Position P/N: 188039 and then Labware Editor force closes itself. Has anyone experienced this problem, and what is the fix? Thank you!

---

## [Reply #11] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-08-28T21:31:44.375Z*

Hi [@LiquidHandlerler](/u/liquidhandlerler),

I would suggest taking a look at the Windows Event Viewer logs for any signs of the application crashing and its faulting modules. My guess would be that it has to do with DirectX or a similar graphics-related driver as the point at which you are experiencing the crash is when a 3D model is loaded into the Editor to begin selecting the individual MFX modules. I will also note that this is the point in the dialog that I’ve noticed a small delay between switching from one window to the next.

[![{494900E0-DFAF-41E5-B3F8-3B0F65EAAF45}](images/2130_001_bdd4d98d109f0f23f9e33ddf4c23f0dbd8c88cea_2_690x383.png)

{494900E0-DFAF-41E5-B3F8-3B0F65EAAF45}1269×705 17.8 KB](images/2130_001_bdd4d98d109f0f23f9e33ddf4c23f0dbd8c88cea_2_690x383.png "{494900E0-DFAF-41E5-B3F8-3B0F65EAAF45}")

Alternatively, it could be due to folder permissions as the drop-down lists are populated from files existing in various Hamilton subfolders.

Thank you,  
Dan

---

## [Reply #12] Paul Gabriel (@LiquidHandlerler)
*Posted: 2025-08-29T12:11:28.828Z*

Hi [@DanHartman\_Hamilton](/u/danhartman_hamilton), it makes sense that Labware Editor is crashing when a 3D model is being loaded because I’m also having trouble having the 3D Deck Mode in Method Editor. I get a “Class not registered” error and it automatically switches to 2D mode. How would I fix this? Thank you!

---

## [Reply #13] UCantBcereus (@UCantBcereus)
*Posted: 2025-08-29T13:41:56.556Z*

Check out [this post](https://labautomation.io/t/venus-4-5-vector-error/3445/2) or [this post](https://labautomation.io/t/3d-view-disappeared/2900) from [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) and or [this one](https://labautomation.io/t/lay-deck-layout-appearance-in-method-editor/6131/3) from [@NickHealy\_Hamilton](/u/nickhealy_hamilton) to see if there’s a DirectX installer in your installation media for your Venus version (or from Nick’s post) and see if you can repair that functionality that way.Not sure to be fair if there’s a different version of the installer for the Venus version that you are running.

---
