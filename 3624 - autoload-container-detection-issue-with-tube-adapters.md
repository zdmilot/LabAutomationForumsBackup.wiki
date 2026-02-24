# Autoload - Container detection issue with tube adapters

- **Topic URL:** https://labautomation.io/t/autoload-container-detection-issue-with-tube-adapters/3624
- **Topic ID:** 3624
- **Total Posts:** 4

---

## [Question #1] l (@Not-So-EasyBlood)
*Posted: 2024-05-13T18:20:04.210Z*

Hey friends, I have a method that uses 15 mL conical tubes in a standard 24-position carrier, but the tubes we use require tube adapters that get detected as containers during loading, and these throw barcode reading errors. Currently I work around this by removing any adapters where there aren’t going to be tubes, but we have 8 of these carriers (totaling 192 positions) wed have to insert/remove adapters for between each run. The adapters arent super easy to remove either, I have to use a spare tip to push the carrier’s tongue in and pull the adapter out at the same time, and the end users wont have the supreme dexterity that I have ![:smiley:](https://labautomation.io/images/emoji/twitter/smiley.png?v=12 ":smiley:")  
Does anyone know if you can change the container detection to recognize that tube adapters arent tubes so I can just leave all the adapters in?

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-05-13T18:29:45.568Z*

Please see the thread below for some answers along with some options for you to consider:

![](images/3624_001_48.png)
[Sample carrier insert detection](https://labautomation.io/t/sample-carrier-insert-detection/793/4) [Hamilton (Venus)](/c/hamilton-venus/7)

> [@max](/u/max) - Unfortunately there is no workaround, programmatic or otherwise, that will influence labware detection to reconcile the difference between metal fliptube insert that has a tube or not. The tube detect sensor is mounted to a bracket at the bottom of the autoload, and has no movement control via dedicated motors.
> Upon installation, the detector is aligned so that the beam makes contact at a fixed height just below the top surface of the rounded shield mounted to the far left of the autoloa…

---

## [Reply #3] l (@Not-So-EasyBlood)
*Posted: 2024-05-13T19:08:08.201Z*

Unfortrunate, but very helpful! Thanks as always Eric

---

## [Reply #4] bowlineknot (@bowlineknot)
*Posted: 2024-05-13T19:52:14.032Z*

I’m not sure if these are set positions between each method, maybe you can sync the positions to be the same between methods so you don’t have to remove adapters? Or if changing the method is not a easy lift, maybe get another set of carriers for the other method?  
If it’s a dynamic positioning of the tubes then yeah, not much you can do. ![:frowning:](https://labautomation.io/images/emoji/twitter/frowning.png?v=12 ":frowning:")

---
