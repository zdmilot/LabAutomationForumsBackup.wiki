# ODTC and PlateLoc Labware Definitions

- **Topic URL:** https://labautomation.io/t/odtc-and-plateloc-labware-definitions/4641
- **Topic ID:** 4641
- **Total Posts:** 17

---

## [Question #1] zachary.milot (@zachary.milot)
*Posted: 2024-10-04T22:48:44.652Z*

I am looking for the Hamilton/Inheco ODTC labware definition for the deck, we have it configured to be in long-side towards the user on our vantage. This is a stand alone integration we have on our deck without a multi device carrier as it is in its own nook off to the side of our Vantage. The labware definitions from Inheco only include the Comfort Lid and Comfort Lid Stacker.

Additionally I’m looking for the definition for the Agilent PlateLoc. These two devices are already working but for the ease of our users and visualizations/dimensions/crash awareness we would love to get these properly on our deck layout!

Wondering if [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) might be able to assist in this?

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-10-07T14:44:30.608Z*

We have a few different ways one can set up the ODTC on/off deck. Can you provide a picture of your carrier?

For the PlateLoc, it can be integrated in a number of ways and the [definition](https://download.hamiltonsupport.com/wl/?id=ykB08Z3NfLt4jbnu0E6HRZjzgpO5VOha) I have is for a righthand side integration. This is a custom integration so depending on your setup, you will have to teach and modify the definition. It does contain a rack definition with a 3D model and the basic template with an “off-deck” handoff that allows you to snap the carrier to the deck. Add the tml carrier and then the rack.

[![image](images/4641_001_9266469b3355f3b87941b760d46b9608e101cf33.png)

image479×515 23.6 KB](images/4641_001_9266469b3355f3b87941b760d46b9608e101cf33.png "image")

---

## [Reply #3] zachary.milot (@zachary.milot)
*Posted: 2024-10-07T19:50:15.036Z*

Thank you [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) !

[![IMG_5184](images/4641_001_7e981c8d2bc975625b9e7c365194b6d5cf3c85d1_2_375x499.jpeg)

IMG\_51842142×2856 1.5 MB](images/4641_001_7e981c8d2bc975625b9e7c365194b6d5cf3c85d1_2_375x499.jpeg "IMG_5184")

Attached above is our ODTC Device on our vantage, it is setup to the right of the deck!

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-10-07T20:00:41.431Z*

Hi Zachary,

Ok this is another custom setup that seems to have the ODTC on a base plate for the MPE2. I do not have a definition for this so a custom one would have to be made. Typically, we develop and provide the definitions when such custom setups are purchased. Please message me separately along with sales order info and SN so I can follow up internally.

Thanks,

Eric

---

## [Reply #5] zachary.milot (@zachary.milot)
*Posted: 2024-10-07T23:01:25.032Z*

I’d be happy to connect offline about this, just need to gather some information and send it over.

As this is for the most part a cosmetic issue and for visualization of the deck components is there a definition written for just the ODTC as a stand alone unit? We were able to put the [MPE]² in the deck layout using the stand alone device labware definitions.

---

## [Reply #6] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-10-08T13:32:41.029Z*

See [this link](https://download.hamiltonsupport.com/wl/?id=QQu2yJllTExN2tAGp8FY3T2UgyC0x1X8) for a definition of the most common setup with an ODTC and a single MTP site, which is typically used for the Comfort Lid.

![image](images/4641_001_836adc6f9e5d97d6e0103fce44849ee7035833c3.png)

---

## [Reply #7] zachary.milot (@zachary.milot)
*Posted: 2024-10-09T22:27:33.632Z*

Does a career definition exist with just the ODTC? For instance the [MPE]2 module we have has a definition of just the device itself which we were able to place in the correct coordinates to visualize this and to make it work with our deck layout. We do have the custom carrier with both the [MPE]2 and the ODTC but having them as individual parts could be advantageous in case we move equipment around or rotate one or the other depending on our future applications.

---

## [Reply #8] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-10-10T12:17:05.096Z*

I do not have a definition for just the module itself, but we can draft one for you. I’ll post it when it’s ready!

---

## [Reply #9] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-10-11T12:42:29.038Z*

See [this link](https://download.hamiltonsupport.com/wl/?id=gCCYda2WEti56AMWpDtbzkF9Jddc5Qua) for a definition for just the ODTC module. Many thanks to [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) for the assist!

[![image](images/4641_001_d7a146daaaeba238e37a328e107024e8cc4aec82_2_458x500.png)

image597×651 81.7 KB](images/4641_001_d7a146daaaeba238e37a328e107024e8cc4aec82_2_458x500.png "image")

---

## [Reply #10] zachary.milot (@zachary.milot)
*Posted: 2024-10-12T18:48:03.301Z*

This is awesome thank you so much [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) and [@BrandonBare\_Hamilton](/u/brandonbare_hamilton)

As an addition/improvement to this is there any way to make this definition a unique carrier to allow for the snapping of plates to the location? I am also wondering about the same principle for the PlateLoc

Both look fantastic on the deck for visualization and user usability but if we can make them even more usable/allow for a plate position this could benefit the entire community/improve Venus usability for years to come!

---

## [Reply #11] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-10-14T13:15:19.994Z*

See [this link](https://download.hamiltonsupport.com/wl/?id=49B1DU8mXVRsmdc5zLvEukiUtJse0R7M) for a zip that includes a new definition called ODTC\_Site along with the one just previously shared.

Also included is a template definition is just 1 track (similar to the PlateLoc) but it uses the same offset location as the ODTC carrier that the NGS STAR uses. On the plate site for the template, you can snap the new ODTC definition and a plate rack file.

![image](images/4641_001_9bc6b59e98cad6cc7c273c37402853d1f372ac81.png)

---

## [Reply #12] zachary.milot (@zachary.milot)
*Posted: 2024-10-15T14:45:49.451Z*

This is incredible! Thank you!!

---

## [Reply #13] zachary.milot (@zachary.milot)
*Posted: 2024-10-15T16:29:17.838Z*

I did see that the carrier definition and the 3d object for the ODTC are separate is this because a carrier must fit at least one full deck row to be able to be defined as a carrier/be able to accept plates?

---

## [Reply #14] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-10-15T16:43:41.328Z*

The template definition, ODTC\_Location, is one track that allows you to “snap” it to the deck and adjust the associated plate site according to your off-deck handoff. Each track on a deck is 22.5mm so the template must be in increments of that to be able to snap (note that 6 track carriers are 135mm wide).

You would then add the ODTC\_Site rack to the plate site so you can “snap” it to the plate site.

And the plate site associated with the template also accepts the labware that you intend to use. The plate site is defined as 127x86 so your labware must be defined with those dimensions as well.

See this recent post that provides more insight on this approach with templates:

![](images/4641_001_48.png)
[Template design for external devices](https://labautomation.io/t/template-design-for-external-devices/4713) [Hamilton (Venus)](/c/hamilton-venus/7)

> Hi there,
> I recently invested in an IPG upgrade for our vantage so I can integrate third party devices (a4s, xpeel, hettich sbs 300 centrifuge and an lvl decapper). I’m confident that I can program the library’s / drivers myself but am struggling with template design. I guess it has to be kind of similar to the MPE with a baseplate and then the actual device but I’m missing a good example on how to design such a template / carrier. Can any of the Hamilton guys enlighten me here?
> Best
> Dominik

---

## [Reply #15] zachary.milot (@zachary.milot)
*Posted: 2024-11-01T12:55:47.461Z*

Does anyone happen to have the labware definition for the HiG centrifuge?

---

## [Reply #16] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-11-05T16:01:33.266Z*

I don’t have a labware definition, but I uploaded a [3D model](https://download.hamiltonsupport.com/wl/?id=gPaJeV7mbajImW7x9pK8zE9Q1WEcixsm) that you could use. It’s not the most detailed model, admittedly…

---

## [Reply #17] zachary.milot (@zachary.milot)
*Posted: 2024-11-06T19:55:08.691Z*

Honestly that looks fantastic; thank you so much!

---
