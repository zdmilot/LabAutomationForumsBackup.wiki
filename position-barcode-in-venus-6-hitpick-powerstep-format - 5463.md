# Position Barcode in Venus 6 Hitpick Powerstep format?

- **Topic URL:** https://labautomation.io/t/position-barcode-in-venus-6-hitpick-powerstep-format/5463
- **Topic ID:** 5463
- **Total Posts:** 10

---

## [Question #1] Forrest Hsu (@MelloMood)
*Posted: 2025-01-31T01:48:00.063Z*

Hi all!

I’ve been playing around with Venus’ Hitpick Powerstep and I noticed this little blurb when setting up worklist handling.

[![image](images/5463_001_a52a84cd711fcf435961baa5e8e27b042430c60a.png)

image716×283 28.1 KB](images/5463_001_a52a84cd711fcf435961baa5e8e27b042430c60a.png "image")

If I understand this correctly, this could allow for a unified worklist that contains barcodes read from tubes and plates, and transfer the contents between tubes and plates quite easily if I use position barcodes. Based off of my current understanding of labware barcodes and position IDs, this sort of mixed-level transfer is fairly difficult as plate barcodes require a additional position IDs while tube barcodes don’t accept position IDs, as they are a position barcode rather than a rack barcode.

However, I have no idea what format Venus is expecting a well position barcode to be. Is it something like `platebarcode_A01` or `platebarcode_001`? Or is this something exclusive to plates like matrix plates, where each well is truly uniquely barcoded?

I’m dreaming of a “universal” hitpick method that allows our users to use a single worklist template set up most everything, and let autoloading and a few dialogs figure out the rest. Hopefully someone can shed some light on how to format a well position barcode/how to generate them and I can make this happen!

Thanks,  
Forrest

---

## [Reply #2] Matthew Smith (@MatthewSmith_Hamilton)
*Posted: 2025-01-31T16:31:05.448Z*

Hello,

While my understanding of the hitpicking powerstep is very limited, the position barcode refers to the actual barcode of a given position as a string value. So from your example above, the entire strings “platebarcode\_A01” and “platebarcode\_001” are in their entirety barcodes with no reference to their actual position on a given rack. The labware barcode just below that section in the powersteps is the actual barcode of the rack or sample carrier itself.

Note that whether a plate is a matrix rack or a regular rack, a user and Venus can assign barcodes to both the rack and each position as they so choose. Those barcodes are used for sample tracking purposes and can be the actual barcodes found on the physical labware that you can see and read, or anything else (you could assign 1 rack barcode and 96 position barcodes to a microtiter plate even if it doesn’t have visible barcodes on it).

Positions like A1, B1, C1 or 1, 2, 3 (for sample carriers) are string values found in the actual labware definition. These are called position IDs in the same section of the hitpicking powerstep.

The other thing about the hitpicking powerstep is that the user has a choice for “find on deck” or “assign barcode to position”. Prior to getting to the hitpicking step in your method, if you already assigned barcodes to racks, carriers, and their respective individual positions, then you can use the “find on deck” option to search the deck for the barcodes you specified in your worklist. This will be independent of the position ID requirements. Alternatively, if you have not assigned barcodes when getting to the hitpicking step in your method, then the only option is to “assign barcode to position” meaning that the position ID specified in the worklist at the specified labware will be assigned the position barcode during (or after) the hitpicking process.

I hope this helps!

---

## [Reply #3] Forrest Hsu (@MelloMood)
*Posted: 2025-01-31T18:37:28.838Z*

![](images/5463_001_48.png) MatthewSmith\_Hamilton:

> (you could assign 1 rack barcode and 96 position barcodes to a microtiter plate even if it doesn’t have visible barcodes on it).

Ok, so if I understand correctly, autoload will read and attach a rack barcode to a plate, but no position barcode is generated. Position barcodes will have to be generated in a separate step and attached to the wells in the plate prior to the hitpick if I want to use the “find on deck” functionality with both plates and tubes in the same step utilizing a position barcodes.

This is specifically to enable autoloading plates and tubes and to use “find on deck” in a hitpick powerstep. Does this idea of making and assigning computed position barcodes for plates (concatenating the scanned barcode and well positionID) and using the autoload position barcodes for tubes make the most sense for this purpose? Is there a simpler way to do this?

Best,  
Forrest

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-02-03T14:52:33.912Z*

Hi [@MelloMood](/u/mellomood) ,

It really depends on what you are looking to accomplish. If you are always transferring from set positions, then a simple sequence input / output should take care of your situation.  

[![image](images/5463_001_355edd9b5983af72aba7b07a4192afc789da94d8_2_690x471.png)

image1360×929 85.1 KB](images/5463_001_355edd9b5983af72aba7b07a4192afc789da94d8_2_690x471.png "image")

If you want the ability to find the plate and transfer from/to wherever it is on the deck, then that is where the plate barcode option will shine. This will find the plate on the deck, even after the plate has been transported. You would just need to include a second column that includes the wells that you want to transfer from/to.

Consider barcodes within PowerSteps as dynamic Labware ID/Position ID combo for container barcodes and dynamic Labware ID for plate barcodes.

You can still work with a universal worklist, the users just have to know what well they want to pick from in particular plate barcodes.

For example, the list below could be used to cherry pick from 2 plates and then dispensed in order to a target plate.

![image](images/5463_002_c0809e14d56e151c2a1fb14b2e17610445b1c187.png)  

[![image](images/5463_003_22d95248b272d468b930a1ca35ca3bcd08b140fb_2_690x471.png)

image1360×929 110 KB](images/5463_003_22d95248b272d468b930a1ca35ca3bcd08b140fb_2_690x471.png "image")

If the users want to dictate the target plate, you can add a third column that dictates a target plate barcode. If a target well is not specified, then it will progress the sequence in order of the plate sequence on the deck.

---

## [Reply #5] Forrest Hsu (@MelloMood)
*Posted: 2025-02-03T16:10:48.898Z*

Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton),

I think there’s a miscommunication happening! I current use the plate barcode option and use the Labware ID/Position ID for worklists, and it works great for plate only workflows. I have a couple of workflows where hitpicking from barcoded *tubes* held in ~~sample racks~~ *sample carriers* into plates would be very useful. One example is spiking in controls, which have been aliquoted in tubes, into assay plates.

I want the ability to find plate(s) AND/OR tube(s), and transfer to/from wherever they are on the deck.

---

## [Reply #6] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-02-03T17:20:53.769Z*

Hi [@MelloMood](/u/mellomood) ,

That is certainly possible, but it will require additional hardware to be able to accomplish. Scanning tubes in sample tube carriers achieves this using the autoload. When the barcode is scanned, it is applied to the tube (well position).

However, the autoload can only scan the side of a tube rack that fits within a SBS position on a plate carrier. To be able to scan the tubes within a tube rack, you would need something like the easyCode carrier or LabElite that can take a picture of the bottom of the tube rack to be decoded. Once they are decoded, they can be applied to the tube rack labware and then the PowerStep will work as you want it.

If you do not have the ability to scan the tube rack barcodes, you have to tell VENUS where the tubes are located within the tube rack. This can be done by reading through the worklist and setting the barcodes with the **Set Labware Barcode** function within **Data Handling Steps**. You can also set barcodes to positions using this same technique for tubes that are always in the same location.

[![image](images/5463_001_d05e5c9bf0ada50c5fcdb8313b4d7717e9fcd516.png)

image729×507 38.3 KB](images/5463_001_d05e5c9bf0ada50c5fcdb8313b4d7717e9fcd516.png "image")

Unless the barcode is specified to the sample tracking, VENUS will not know where it is on the deck.

---

## [Reply #7] Forrest Hsu (@MelloMood)
*Posted: 2025-02-03T17:29:33.801Z*

Sorry, further clarification due to incorrect verbiage. I meant sample carrier, not sample rack. I want to scan tubes and plates using the autoload using the respective carriers that allow for scanning of the tubes or plates, but then hitpick between the scanned tube barcodes and the scanned plates/specified wells in given plates.

---

## [Reply #8] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-02-03T18:44:04.633Z*

Hi [@MelloMood](/u/mellomood) ,

Ok thank you for the added clarification. This is something you can try to accomplish this goal.

![image](images/5463_001_c1cbc729dcc0d70906c8e00f162d182a3f739a3d.png)

The green rows would correspond to a plate where you specify the plate barcode and well to aspirate from. The blue rows correspond to tube barcodes where only a barcode is specified (well is marked as a - ).

Within the PowerStep, you can add filters. See below for Plate based filtering:  

[![image](images/5463_002_d94f8e24e004175e3fd7d1b78e6f6ea61ba77a5c_2_690x388.png)

image1649×929 53.6 KB](images/5463_002_d94f8e24e004175e3fd7d1b78e6f6ea61ba77a5c_2_690x388.png "image")

Notice that the Position ID and Labware Barcode are marked in the Data Mapping.

For Tube based filtering see below:  

[![image](images/5463_003_9601c27a4594717d400522b928115ff7cbc2b290_2_690x390.png)

image1634×925 50.9 KB](images/5463_003_9601c27a4594717d400522b928115ff7cbc2b290_2_690x390.png "image")

For these positions only the Position Barcode is mapped.

This does require two commands to be called, but only one worklist is needed. If the filter returns 0 rows, the transfer will be skipped.

[![image](images/5463_004_1952766bf2edfad0836bff4d150322998feb2603_2_689x131.png)

image1299×247 25.6 KB](images/5463_004_1952766bf2edfad0836bff4d150322998feb2603_2_689x131.png "image")

---

## [Reply #9] Forrest Hsu (@MelloMood)
*Posted: 2025-02-03T20:51:06.923Z*

Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) ,

OK! My understanding is that the filtering you suggest above will let me select plates OR tubes as the source from a worklist, and I would have to do the same sort of filtering on the destination barcodes as well. What I think is being suggested is to filter the worklist depending on if plates or tubes are the source/destination, and run a seperate hitpick command for each combo?

![image](images/5463_001_d19c16642feba40289ad28fd4fd41a33245f5b85.png)

---

## [Reply #10] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-02-03T21:53:43.766Z*

Hi [@MelloMood](/u/mellomood) ,

Correct in this scenario you would run your Cherry Pick steps four times. One for each scenario that you specified.

---
