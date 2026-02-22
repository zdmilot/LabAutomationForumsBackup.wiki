# Tip type and Liquid Class

- **Topic URL:** https://labautomation.io/t/tip-type-and-liquid-class/6804
- **Topic ID:** 6804
- **Total Posts:** 6

---

## [Question #1] Andrea (@Andreaf)
*Posted: 2025-10-31T14:29:23.647Z*

Hi there,  
in our lab we are having some nasty issues with bubbles ejected during the dispense procedure. The issue seems random or, at least, we did not find any pattern in this behaviour.  
We nornally use the standard **300uL black filtered tips**, but the non-transparency of the tip does not allow to investigate at which point of the process the air enters the tip (during aspiration? during transport? during dispense? etc…).

To investigate the source of issue, we were thinking about using the **300uL clear tips** so that we hope to “see” the source of issue and solve it, maybe by modifying some parameters in the LiquidClass, and then get back to the standard black ones for “real” experiments.  
However, clear tips are available only unfiltered.

My question is:

- are the clear unfiltered tips identical to the black filtered ones as far as geometry is concerned?
- what can happen if I set a LiquidClass by using the unfiltered tips and, then, I switch back to the filtered ones? Do I have to expect minor consequences (e.g. slightly worse precision/accuracy) or I risk to nullify any advantage introduces by the optimized LiquidClass?

Thank you!

---

## [Reply #2] Evan (@evwolfson)
*Posted: 2025-10-31T14:44:25.152Z*

Tips are probably a smaller contributing factor than the type of liquid and/or liquid class in use. Is this a soapy or viscous solution? Things like dispense speed, blowout, etc are all going to have much bigger impact than the tip type.

For a quick test you can likely just pick up a benchtop pipette and try to figure out some cases that lead to bubble formation.

Lots of great resources on this site to help with LC creation, and feel free to add some info about your specific liquid type and folks will definitely chime in with suggestions

![](images/6804_001_1720_2.png)
[An introduction to Liquid Classes](https://labautomation.io/t/an-introduction-to-liquid-classes/1997) [Hamilton (Venus)](/c/hamilton-venus/7)

> Hi all,
> I just wanted to share that I am hosting a [webinar this Thursday](https://event.on24.com/wcc/r/4285536/057776D5D61F3F788AB428F36421B315), August 17th at 11am PST with [@Michael\_Vuke](/u/michael_vuke). We’ll provide a general overview of liquid handling methodology, liquid classes, and ways to monitor to ensure proper transfers.
> There are also some other threads on this forum that cover these topics:
> [Liquid Class Optimization](https://forums.pylabrobot.org/t/liquid-class-optimization/135)
> [Liquid Handling Guideline](https://forums.pylabrobot.org/t/liquid-handling-guide/725)
> [Mixing and Bubbles](https://forums.pylabrobot.org/t/mixing-and-bubbles-pre-wetting-tip-in-serum-and-associated-problems/1874/3?u=nickhealy_hamilton)
> The webinar will be recorded for those who can’t attend in person. Thank you!
> -Eric

---

## [Reply #3] Nat (@Nat)
*Posted: 2025-10-31T14:54:07.442Z*

As far as clear vs black tips, you use them interchangeably. For filter vs unfiltered tips, I am sure it is the same since I did look into the liquid class for both, and they are identical. I also use them interchangeably in my protocols, as long as cLLD is not used, which then requires the black tips.

![](images/6804_001_48.png)
[Clear vs Conductive Tips](https://labautomation.io/t/clear-vs-conductive-tips/2878) [Hamilton (Venus)](/c/hamilton-venus/7)

> Hello everyone,
> I am thinking about switching to clear tips, temporarily, to optimize a liquid class that involves transferring small volumes (3 uL using the 50 uL tips on 96-head). I am currently using the black conductive tips but I cannot see if the pipetting volume is consistent throughout a full 96 plates and it takes a lot of resources and time to confirm it after the experiment.
> The issue is that I noticed that I do not have any labware or liquid class files for any of the clear tips. I…

As for optimizing the liquid class, as [@evwolfson](/u/evwolfson) stated, you can reference the Hamilton liquid handling ebook for guidance on how to optimize your pipetting technique based on the type of liquid you are working with.

![](images/6804_002_7a001b4c2d7272ed7ed81d03ccfaefa3d8a92e90.png)
[Hamilton](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Guides%2FeBook_Liquid%20Handling%20Reference%20Guide_Revision2_Final.pdf&mode=grid)

### [eBook\_Liquid Handling Reference Guide\_Revision2\_Final.pdf](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Guides%2FeBook_Liquid%20Handling%20Reference%20Guide_Revision2_Final.pdf&mode=grid)

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-10-31T14:58:40.026Z*

Just to clarify that Hamilton does offer clear, filtered tips. To answer your questions -

- Yes, they are the same geometry
- For development purposes, I would recommend just using the same tip rack definition and liquid class you’re currently using, but physically use clear tips. The LC parameters would be very similar if not identical, clear vs. conductive.

In general, I recommend having some clear tips handy for such work! Feel free to DM me if you just need some samples sent out.

Thanks,

Eric

---

## [Reply #5] max (@max)
*Posted: 2025-11-02T20:01:32.660Z*

as far as I know, clear filtered tips are not available in Europe.

comparing filtered vs unfiltered, I would expect TADM curves to shift due to backpressure by the filter

---

## [Reply #6] Andrea (@Andreaf)
*Posted: 2025-11-03T08:24:07.389Z*

Thank you very much for the answers and the support! We will definitely try the clear tips!

---
