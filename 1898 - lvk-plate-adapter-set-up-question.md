# LVK Plate Adapter & Set up question

- **Topic URL:** https://labautomation.io/t/lvk-plate-adapter-set-up-question/1898
- **Topic ID:** 1898
- **Total Posts:** 6

---

## [Question #1] Austin Crithary (@acrith)
*Posted: 2023-07-27T15:57:08.502Z*

While the LVK comes with a microplate adapter, it’s not listed as a selectable ‘Vial’ when using the LVK method, and I couldn’t find anything related to it in the HSLLVKService library. It’s only mentioned in the User’s Manual (Rev A) once as a provided adapter. Is there a more recent LVK method/library that enables the use of the microplate adapter?

Another question, you’re supposed to let the scale acclimate to the environment for 60 mins after it’s powered on before use without anything placed on the load cell, but we’ve noticed that we have to wait an additional 30-60 mins for the scale to stabilize after any labware/pedestal/adapter is moved to/from the load cell. We previously had a scale that would take even longer, and had it replaced by service. Even the new one takes this long. Any suggestions to save us a little time so it doesn’t take over 2 hours to even start using the LVK?

---

## [Reply #2] UCantBcereus (@UCantBcereus)
*Posted: 2023-07-27T16:07:26.175Z*

Hi [@acrith](/u/acrith)!

I would check out the [Post](https://forums.pylabrobot.org/t/mettler-toledo-wxs205sdu-balance-zeroing-issues-on-tecan-freedom-evo-but-not-on-hamilton-vantage/974) that I made last year when I also had problems with this.

Invest in an anti-static gun or fan. Using that has helped us tremendously in allowing the scale to stabilize faster. Waiting a period of time is still helpful so that it can acclimate to temperature and humidity, but if you still see fluctuations after the initial acclimation period, then hit the balance adapter/labware with the anti-static device.

It would be worth checking into the humidity of your lab as well with a monitor. We have a harder time in one of our labs because it gets pretty dry during the winter months.

---

## [Reply #3] Austin Crithary (@acrith)
*Posted: 2023-07-27T17:07:08.338Z*

Thanks [@UCantBcereus](/u/ucantbcereus) for pointing me to your post. This is going to be a life saver! Mind providing the model(s) of the antistatic devices you used?

---

## [Reply #4] UCantBcereus (@UCantBcereus)
*Posted: 2023-07-27T17:53:59.015Z*

Hi [@acrith](/u/acrith) ,

We use [this Milty one](https://www.amazon.com/Milty-5036694022153-Zerostat-Anti-Static-Blue/dp/B0033SHDSS/ref=sr_1_2?crid=2ZAQMO7C4HCOI&keywords=static%2Bgun&qid=1674740858&sprefix=static%2Bgun%2Caps%2C111&sr=8-2&ufe=app_do%3Aamzn1.fos.f5122f16-c3e8-4386-bf32-63e904010ad0&th=1). Good luck!

---

## [Reply #5] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-07-31T17:26:51.963Z*

Hi [@acrith](/u/acrith),

Apologies for the delayed response. The plate adapter is used by default when the MPH96 is selected as the pipetting device, so it doesn’t show in the drop-down as the selection gets ignored. When starting a run with MPH96 selected, the load dialog should present with the plate adapter/plate combination on the balance:

[![image](images/1898_001_76af9277e75675ee2262b892e01fd08f26a73e5b.jpeg)

image930×767 66.4 KB](images/1898_001_76af9277e75675ee2262b892e01fd08f26a73e5b.jpeg "image")

That said, the current version of the LVK is v3.1.0.0 Rev B. Let me know if you are not on this version.

Thank you,  
Dan

---

## [Reply #6] Austin Crithary (@acrith)
*Posted: 2023-07-31T18:01:47.729Z*

Hey Dan,

Thanks for the response. This makes sense. I think we’re still on v2.1

---
