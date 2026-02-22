# Load Labware to Deck and Barcode Read Error

- **Topic URL:** https://labautomation.io/t/load-labware-to-deck-and-barcode-read-error/554
- **Topic ID:** 554
- **Total Posts:** 5

---

## [Question #1] Samuel Mohler (@smohler)
*Posted: 2022-10-11T18:49:16.262Z*

I seem to have found an odd bug where if I load a tip rack carrier onto the deck mid method using the DevLibrary and then run the LoadCarrier step the barcode step return data always seems to come back with zeros *and no leading 1’s for errors in the step return*

This does *not* happen when I load carriers and plates onto the deck mid-run, so this stark difference makes me believe it has something to do with the tip carrier being loaded in the middle of the method using this DevLibrary run.

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton), [@ChristianHafele\_Hamilton](/u/christianhafele_hamilton), [@WilliamCham\_Hamilton](/u/williamcham_hamilton) am I jsut being a big dumb dumb or is this really a blockage.

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-10-11T19:53:44.799Z*

[@smohler](/u/smohler) - This is likely due to the labware definition of the tip carrier (.tml file) you are using, and the associated labware properties of that carrier. Some of the default labware definitions have barcode scanning of associated racks turned off.

I recommend the following TML if you aren’t already using it (installs with VENUS):

C:\Program Files (x86)\HAMILTON\LabWare\ML\_STAR\TIP\_CAR\_480BC\_A00.tml

If you view the TML carrier definition, you can view its assigned/defined labware properties (you can also view these by selecting the carrier on the deck layout, but you said you were instantiating the labware using the HSL device library).

[![image](images/554_001_cb0b29e8eec59c0dce03b5051251a78ffbc900a4.png)

image423×712 9.18 KB](images/554_001_cb0b29e8eec59c0dce03b5051251a78ffbc900a4.png "image")

  
![image](images/554_002_35a8bf1054dce1089104a7e53d29dcda93b24bcc.png)

Many of these properties dictate how the carrier is interacted with during loading/scanning

---

## [Reply #3] Samuel Mohler (@smohler)
*Posted: 2022-10-11T22:41:27.077Z*

[@NickHealy\_Hamilton](/u/nickhealy_hamilton) so should the parameters match exactly what you have on the screen. I load the the BC version of the tml file which solved a problem I earlier with the autoload scanner not even turning over to read.

Now it is turning over to read accept the the step return is just all zeros and the leading string is 0 indicating it doesn’t even sense a no read error

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-10-11T23:13:14.635Z*

[@smohler](/u/smohler) - I need a bit more detail to better understand what the scenario is. The labware properties for scanning should work fine if you are using the TIP\_CAR\_480BC\_A00.tml definition.

If you are using the dev library to load the carrier to the deck, are you subsequently using the dev library to loading tip racks onto the sites of the carrier before using the ‘Load Carrier’ command (I assume you are using this command as you are parsing the step return from it)?

The default action of the Load Carrier command uses the “?” joker to specify the position string that dictates which carrier sites will be scanned.

![image](images/554_001_84575237d400f4d2ccff370f80b0bbdb76fc5ae4.png)

“?” will auto dictate that any sites with labware should be scanned, so if the carrier is devoid of labware, the autoload will rotate during scanning, but will not retrieve data from the carrier. This would also prevent any ‘No Barcode’ errors.

If this is not the case, I would need you to please link run traces with the load step returns traced out, as well as a .pkg of the method.

-Nick

---

## [Reply #5] Samuel Mohler (@smohler)
*Posted: 2022-10-11T23:36:53.337Z*

This was set to “?” but before I use the LoadCarrier step I load tips onto the carrier sites as well. I changed this to “1,2,3,4,5” and when I go in tomorrow I will see if that works.

---
