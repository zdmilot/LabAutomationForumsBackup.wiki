# Load Carrier - Labware Barcode Error

- **Topic URL:** https://labautomation.io/t/load-carrier-labware-barcode-error/2789
- **Topic ID:** 2789
- **Total Posts:** 3

---

## [Question #1] Martin (@Martin)
*Posted: 2024-01-18T06:10:18.195Z*

Hello everyone,

I’m wondering how to get the exact results of a LoadCarrier step. More precisely, I would like to investigate at which position there is no sample, a sample without a readable barcode, or a sample with a readable barcode.

I don’t want to open the error handling window right away, where I can enter the barcode myself, but first read out the available data for each position individually.

Is that somehow possible?  
I can’t find the information in the ReturnValues of the LoadCarrier SingleSteps, there is only the MainError = 5 (Slave Error = 0).

Any ideas?

Thank you very much  
Martin

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-01-18T21:08:54.272Z*

Hi [@Martin](/u/martin) ,

Sample tube carriers with standard tubes (no micro centrifuge tubes) can return the difference between ***Barcode Not Detected*** and ***Tube Not Detected***. You do need to ensure the sample tube carrier has the property ***MlStarCarPosAreRecognizable*** defined as ***1***. Plate scanning will not allow detection outside of barcode error on the STAR line.

[![image](images/2789_001_93cb6d63e1a2bca37ccf27beb820370c46903146.png)

image813×342 14.7 KB](images/2789_001_93cb6d63e1a2bca37ccf27beb820370c46903146.png "image")

The main error codes you can use for your filter are:

- 0 = Success
- 5 = Barcode error (tube exists)
- 106 = Tube not detected

For the load single step, you want to use the positions “\*” which tells the Autoload to scan all the positions. Alternatively you could use “1,2,3” which tells the Autoload to expect tubes in positions 1, 2 and 3. Using “?” will tell the Autoload to only scan positions that a tube is detected and will not return the 106 error code as those positions will get automatically skipped.

![image](images/2789_002_d913eea13d292c3f53f6180a3a5812979c910a45.png)

The logic that I used to filter this information out can be seen below:

[![image](images/2789_003_9f7988b2275984f05d47013a322774ad3525a6d6_2_422x500.png)

image756×894 66.6 KB](images/2789_003_9f7988b2275984f05d47013a322774ad3525a6d6_2_422x500.png "image")

The end result after scanning the tube carrier is 3 sequences based on the error that was returned.

Hope this helps!

---

## [Reply #3] Martin (@Martin)
*Posted: 2024-01-22T07:02:23.998Z*

Thank you [@BrandonBare\_Hamilton](/u/brandonbare_hamilton)  
setting the property MlStarCarPosAreRecognizable was the issue in my code.

Best regards  
Martin

---
