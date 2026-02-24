# Template design for external devices

- **Topic URL:** https://labautomation.io/t/template-design-for-external-devices/4713
- **Topic ID:** 4713
- **Total Posts:** 5

---

## [Question #1] Dominik Buchner (@dominik.b)
*Posted: 2024-10-15T12:43:44.799Z*

Hi there,

I recently invested in an IPG upgrade for our vantage so I can integrate third party devices (a4s, xpeel, hettich sbs 300 centrifuge and an lvl decapper). I’m confident that I can program the library’s / drivers myself but am struggling with template design. I guess it has to be kind of similar to the MPE with a baseplate and then the actual device but I’m missing a good example on how to design such a template / carrier. Can any of the Hamilton guys enlighten me here?

Best  
Dominik

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-10-15T13:38:14.849Z*

Hi Dominik,

I uploaded a [quick guide on teaching off-deck positions](https://download.hamiltonsupport.com/wl/?id=0rsixf3akovZOKbHy7e3gPdoahoRGht5) with an iSWAP (or iPG) that includes some instructions on how to create a template for an off deck plate site.

Also, check out this thread where we shared examples of such templates for the PlateLoc and ODTC.

![](images/4713_001_1720_2.png)
[ODTC and PlateLoc Labware Definitions](https://labautomation.io/t/odtc-and-plateloc-labware-definitions/4641/11) [Venus Questions](/c/hamilton-venus/venus-questions/31)

> See [this link](https://download.hamiltonsupport.com/wl/?id=49B1DU8mXVRsmdc5zLvEukiUtJse0R7M) for a zip that includes a new definition called ODTC\_Site along with the one just previously shared.
> Also included is a template definition is just 1 track (similar to the PlateLoc) but it uses the same offset location as the ODTC carrier that the NGS STAR uses. On the plate site for the template, you can snap the new ODTC definition and a plate rack file.
> [image]

---

## [Reply #3] Dominik Buchner (@dominik.b)
*Posted: 2024-10-15T15:10:30.728Z*

As always, thank you so much ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:") exactly what I was hoping for

---

## [Reply #4] Dominik Buchner (@dominik.b)
*Posted: 2024-10-21T12:42:38.260Z*

I just realised something else, and maybe [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) you can tell me if I’m right here: Does the additional IPG limit channel access just as it is with a 12/16 channel system? What additional considerations would I have to make / is there a good solution already to avoid collisions, or do I have to reorder all sequences to make this work?

---

## [Reply #5] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-10-21T15:17:54.515Z*

Hi [@dominik.b](/u/dominik.b)

The addition of an IPG does not have any impact on channel Y access. However, for systems with more than 8 channels IPG minimum Y access will be affected (9mm per channel higher than 8). For 12 and 16 channel systems, some IPG grip directions will not be available to use for accessing labware at the very front of the deck. If your system is 8 channels, there will be no restrictions.

Thanks.

-Nick

---
