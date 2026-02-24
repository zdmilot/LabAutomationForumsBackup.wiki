# Droplets on sidewall - Hamilton Vantage

- **Topic URL:** https://labautomation.io/t/droplets-on-sidewall-hamilton-vantage/2283
- **Topic ID:** 2283
- **Total Posts:** 2

---

## [Question #1] Mike Mueller (@MikeMueller)
*Posted: 2023-10-10T14:34:34.049Z*

Hi Hamilton gurus and [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton),

I am working on a Hamilton Vantage running Venus on Vantage 4.6. The script is setup with multi-dispense and is using Jet Partial style liquid classes. We are seeing droplets on the sidewalls of the deepwell plate, at approximately the height it is set to dispense - currently dispensing water in testing. In the various wells, it is occurring seemingly randomly on different sides - sometimes the left sidewall, sometimes the top, in other cases the right.

I tried making some changes to dispense rates and some of the other liquid class settings. I am wondering if there may be a touchoff setting buried somewhere that I am missing. The script command in this script is one of the higher level commands that just takes in variables - the sequences, the liquid class, the height from the bottom, etc., so outside of the liquid class parameters and plate definitions, I’m looing for what other knobs to turn to try to dial this in.

Thank you,  
Mike Mueller

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-10-11T12:30:35.909Z*

Hi Mike,

[This thread](https://forums.pylabrobot.org/t/post-dispense-tip-touch-on-starlet/2255) shows how to enable/disable the side touch.

There is a section on best practices for multi-dispensing in the [liquid handling reference guide](https://download.hamiltonsupport.com/wl/?id=3K6ze7GFF9olqVKniRfvdofqsVq5tnOm). The guide also covers each liquid class setting.

For jet part dispenses, there is a parameter called the Stop Back Volume that is *only enabled for this mode*. This is a volume that is aspirated again immediately after the dispense. So it dispenses the aliquot and then aspirates this stop back volume quickly to prevent excess liquid from coming out. Its value would depend on the aliquot volume and liquid property but typically is set to 5-12µL range.

The recommended approach is to set this value so that there is no air gap at the end of the tip in between the multi-dispenses.

Proper stop back volume - no air gap at the end of the tips  

[![image](images/2283_001_c19450d4fb0e7be5014a1e84d6e8d1da3c2d9dd5.jpeg)

image949×739 46.5 KB](images/2283_001_c19450d4fb0e7be5014a1e84d6e8d1da3c2d9dd5.jpeg "image")

Excessive stop back volume - too much of an air gap at the end of the tips  

[![image](images/2283_002_d0d761bdb54a789c30092421bf8b40a69e20db7d.jpeg)

image954×763 45.7 KB](images/2283_002_d0d761bdb54a789c30092421bf8b40a69e20db7d.jpeg "image")

I hope this helps!

---
