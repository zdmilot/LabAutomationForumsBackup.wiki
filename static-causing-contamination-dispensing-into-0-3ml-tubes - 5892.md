# Static causing contamination dispensing into 0.3mL tubes

- **Topic URL:** https://labautomation.io/t/static-causing-contamination-dispensing-into-0-3ml-tubes/5892
- **Topic ID:** 5892
- **Total Posts:** 5

---

## [Question #1] cdm (@cdm)
*Posted: 2025-04-16T20:46:24.709Z*

I have been testing a new method that does double elution of DNA from a source deep well plate, using 50ul tip, 8 channel, Hamilton starlet.  
There were no issues when transferring into 1.5mL screw cap tubes in the 32 tube carrier.  
I first transferred 20-50ul of DNA into the empty tube, and then repeat that again (new tip) with another 20-50ul into the tubes which now have some liquid in them.  
cLLD wasn’t working reliably for dispense and i was worried also about splashing, so I elute 1mm from the bottom.

I recently switched to elute into Hamilton storage 0.3mL 2D matrix barcoded tubes, and suddenly we are seeing a lot of contamination between wells.  
We have confirmed contamination is happening at this step and now think it is due to static.  
Specifically, we noticed sometimes there is liquid on the exterior of the tip (side not bottom) after the second transfer, and assume static pulls some liquid off causing the contamination.

Of note - lab humidity is 40-60%, contamination is worse with higher volumes (50ul vs 20ul), we dont see drips at the end of the tip, contamination has so far only been seen on the 2nd elution step (when dispensing into tubes with liquid), slowing dispense speed didn’t help.  
Dispensing so the tip is above (not in) the liquid and/or waving an antistatic strip over the plate prior to use has helped reduce contamination.

Has anyone else experienced static causing contamination, and/or static issues with these or similar tubes, on the hamilton?

I attach a picture of the tubes, as well as an example of the contamination that we verified by adding a fluroescent dye to the reagent and placing paper ontop of the plate to “catch” the contaminanting droplets.  
Note, that we’ve seen droplets spread multiple columns away from the source column.

[![Static](images/5892_001_d38fed96fe82755616ac62b8e0b7ccb5aab83358.png)

Static476×267 141 KB](images/5892_001_d38fed96fe82755616ac62b8e0b7ccb5aab83358.png "Static")

  

[![VersoTubes](images/5892_002_9e76f720e50c782e1176cac1be161a34f7db4871.png)

VersoTubes278×142 37.8 KB](images/5892_002_9e76f720e50c782e1176cac1be161a34f7db4871.png "VersoTubes")

---

## [Reply #2] Steven Osborne (@StevenO)
*Posted: 2025-04-17T11:53:00.754Z*

Hi,  
Are you using core 1 or 2 stopdisks/tips?  
Also would it be possible to see your liquid class being used?  
Do you have any tip-mixing steps prior to aspirate?

We do single dispenses in your volume range into .3mL storage plates with a fixed height of .5mm and haven’t seen any issues. Not tried any double dispensing.  
-Steven

---

## [Reply #3] Evan (@evwolfson)
*Posted: 2025-04-17T13:39:02.919Z*

If it is just static, $100 could fix that

[amazon.com](https://www.amazon.com/Milty-5036694022153-Zerostat-Anti-Static-Blue/dp/B0033SHDSS)

![](images/5892_001_f0c9fa166fb80b8a5e36989ec1a5ff83b48aa810_2_681x500.jpeg)

### [Amazon.com: Milty 5036694022153 Zerostat 3 Anti-Static Gun, Blue : Automotive](https://www.amazon.com/Milty-5036694022153-Zerostat-Anti-Static-Blue/dp/B0033SHDSS)

Milty Zerostat 3 Anti-Static Gun removes static electricity from the surface of any LP, perfect for record cleaning. This device is an anti-static generator which has numerous applications, but for audiophiles, the main use is to remove the static...

**$108.00**

I think there are similar tip/static threads on the forum with success using something like this.

---

## [Reply #4] Anatoly Myaskovsky (@thetoly)
*Posted: 2025-04-17T14:26:06.512Z*

this was a lifesaver in compound management when dealing with powders a lifetime ago

---

## [Reply #5] Sam Burns (@Sam)
*Posted: 2025-04-17T14:28:13.940Z*

Worked in a lab where we needed to remove static on a Hamilton STAR during transfers. This was for a weighing procedure however. We ended up using this ionizer gate (see below) which we could mount on deck on turn on without manually having de-static things. [Ionizer gate](https://www.avantorsciences.com/us/en/product/4788043/ionizer-antistatic-systems-mettler-toledo)

---
