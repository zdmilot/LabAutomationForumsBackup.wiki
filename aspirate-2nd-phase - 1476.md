# Aspirate 2nd phase

- **Topic URL:** https://labautomation.io/t/aspirate-2nd-phase/1476
- **Topic ID:** 1476
- **Total Posts:** 13

---

## [Question #1] awaller (@awaller)
*Posted: 2023-05-05T15:01:21.153Z*

Hi there,  
I am trying to develop a method that starts with samples that have been centrifuged and contain a pellet at the bottom on a 15 mL tube.

I want to aspirate and discard just the supernatant and leave the pellet.  
Does anyone have any advice on the best way to do this ?

I noticed ‘aspirate 2nd phase’ . Does anyone have experience with this ? What would be the best settings for aspirate position ? Do the tips some how detect the second phase or should I just try to optimize a volume to aspirate?

Thanks

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-05-05T15:21:24.121Z*

[@awaller](/u/awaller) - Please review the thread linked below, which goes into some detail about how this can be done using TADM. There are numerous links within the thread that contain more background information and context.

[Detecting clogs using TADM](https://forums.pylabrobot.org/t/detecting-a-clog/1237)

There are also resources in the STAR tools suite, within the pipetting tools library of the suite. I would review the Phase Separation grouping within the demo method that imports with the library to get an idea of the implementation, but you will want to customize for a simpler protocol. STAR tools can be found in [Eric’s materials upload link](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries&mode=grid).

[![image](images/1476_001_7d546a56b5d9438e2d5885d1cb99565cf5609be6_2_517x275.png)

image1450×772 129 KB](images/1476_001_7d546a56b5d9438e2d5885d1cb99565cf5609be6_2_517x275.png "image")

-Nick

---

## [Reply #3] awaller (@awaller)
*Posted: 2023-05-05T16:07:50.122Z*

Thanks.  
I’ll have a look at the TADM material.  
I"m using a Vantage, do the STAR tools also work with that ?

thanks

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-05-05T16:08:54.860Z*

Nick’s recommendation provides the most flexibility and options. The default Aspirate Second Phase command does allow for the detection of the interface between the top phase and the bottom phase of bi-layer liquid and is ideal when using organic solvents and only the bottom layer or top layer must be aspirated. However, it requires the use of Slim Tips to prevent overflow and is not customizable.

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-05-05T16:09:21.195Z*

Yes, they do!

---

## [Reply #6] awaller (@awaller)
*Posted: 2023-05-09T12:59:02.847Z*

I’m trying to use the STAR tools PIP Phase\_Aspiration . Some of the liquid classes with TADM info were defined for non-filter tips. If we are using filter tips will be have to redefine the TADM curves or can we just set change the tip type in the definition ?

Thanks

---

## [Reply #7] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-05-09T13:46:06.523Z*

This is difficult to answer without seeing the sets of curves side by side or superimposed on the same plot (filtered vs non-filtered at the volumes of interest). It also depends on how sensitive you want your detection of phase change, given any potential differences in pressure curve characteristics between the two tip types.

For TADM-based applications of this nature, I have always developed bands based off of pressure curves of a consistent tip type. Additionally, I like to keep tip definitions on deck layout true to the physical rack, so barcode masks are accurate and liquid classes match the intended tip type.

That being said, you can always pull up two sets of curves in the liquid editor and make a judgement call. Just perform a transfer set using filtered and non-filtered and see how they line up.

-Nick

---

## [Reply #8] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-05-09T14:10:46.283Z*

If you are aiming to get proof of function or test code, then yes you can update the tip type to match the liquid class used for the aspiration/dispense. For optimization, you will certainly want to tailor the TADM gaurdbands for the tips that will be used.

-Nick

---

## [Reply #9] Hans-Otto (@yunghans)
*Posted: 2023-07-18T18:46:28.737Z*

Given the fact that your pellet is approximately at the same position:  
How about empirically estimating the best fix height for getting the most liquid into the tip and at the same time having a minimal dead volume in/on the pellet which does not affect your downstream experiments?  
Also, lowering flow rate and adjusting other aspiration parameters could be an option.

We have something similar, however, we use only the supernatant and discard the pellet. So we adjusted our experiment in order to have enough volume above the pellet and then aspirate from a fixed height.

---

## [Reply #10] Huajiang Wei (@Huajiang)
*Posted: 2023-10-31T14:11:39.188Z*

filter is a barrier that will slow air going into tip, and effect pressure. So curve for tip with and without filer will have a shift as following image, which may lead fake clot error. So use the right tip or redefine tadm curve

[![mmexport1698760997471](images/1476_001_eb33ec0d28c308c803af9082a16ca02482896103_2_690x457.jpeg)

mmexport1698760997471800×530 111 KB](images/1476_001_eb33ec0d28c308c803af9082a16ca02482896103_2_690x457.jpeg "mmexport1698760997471")

---

## [Reply #11] Stanlee85 (@Stanlee85)
*Posted: 2026-02-09T16:30:04.039Z*

I too, am dealing with a 2nd aspiration clot errors. I cannot seem to find an easy way to correct this, despite replacing all possible components. Though I’m certain there is an easy fix. Can anyone help with this?

---

## [Reply #12] Stanlee85 (@Stanlee85)
*Posted: 2026-02-09T16:32:29.668Z*

Any advice on recurring false clot errors (during second aspiration only) when using legacy 1000uL pipetting heads and channels?

---

## [Reply #13] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2026-02-17T21:24:26.717Z*

Hi [@Stanlee85](/u/stanlee85) ,

Can you confirm that you are encountering clot errors on the second aspiration (as opposed to second phase). If so, this is because wet tips experience internal pressure differently than dry tips.

If you are using TADM, you will either need to use two different liquid classes (wet tip vs dry tip) or pre-wet your tips and set your TADM bands based on the wet tip status.

---
