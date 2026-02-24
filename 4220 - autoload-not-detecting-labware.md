# Autoload not detecting labware

- **Topic URL:** https://labautomation.io/t/autoload-not-detecting-labware/4220
- **Topic ID:** 4220
- **Total Posts:** 3

---

## [Question #1] l (@Not-So-EasyBlood)
*Posted: 2024-08-01T21:37:31.037Z*

Hey friends, Im trying to load 50 mL tubes on a 12-position sample carrier with an autoload scanner attached and extract barcodes from the loaded labware. Autoload works pretty reliably, but lately its been having huge problems loading these tubes. Error settings for the load command are set to prompt the user for mis-scanned barcodes, but is missing this error due to not even detecting the labware, so the method continues as normal and misses samples. Has anybody else experienced this issue? Thanks everyyone!

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-08-02T15:01:33.500Z*

If you are using the original 1D autoload (shown below) with 50mL conical tubes that do not have a self-standing skirt at the bottom of the tube, then unfortunately this is a known limitation.

[![image](images/4220_001_c13d5359a974e78aacc243e1e795fe61e14be2c1_2_296x250.jpeg)

image693×584 28 KB](images/4220_001_c13d5359a974e78aacc243e1e795fe61e14be2c1_2_296x250.jpeg "image")

Due to the tapered angle of the non skirted conical portion of the tube, which is seated at the detection height of the autoload tube detector, the light reflected off of the angled tube surface does not reflect back to the sensor within the detector. See the following post which provides more detail on how this feature works.

![](images/4220_002_48.png)
[Sample carrier insert detection](https://labautomation.io/t/sample-carrier-insert-detection/793/4) [Hamilton (Venus)](/c/hamilton-venus/7)

> [@max](/u/max) - Unfortunately there is no workaround, programmatic or otherwise, that will influence labware detection to reconcile the difference between metal fliptube insert that has a tube or not. The tube detect sensor is mounted to a bracket at the bottom of the autoload, and has no movement control via dedicated motors.
> Upon installation, the detector is aligned so that the beam makes contact at a fixed height just below the top surface of the rounded shield mounted to the far left of the autoloa…

You will want to disable labware detection for these carriers when using non-skirted 50mL conical tubes in the 12 position sample carrier. This can be done by modifying the following labware property value from 1 to 0:

![image](images/4220_003_6acdcd425eba5f879839d966f120e8794ade67c0.png)

The tube detection height of the new 2D autoload is higher in Z, so I believe this feature would work normally (for future reference).

Thanks.

-Nick

---

## [Reply #3] l (@Not-So-EasyBlood)
*Posted: 2024-08-02T15:33:05.561Z*

Thanks Nick! Glad to know this is a common problem.

---
