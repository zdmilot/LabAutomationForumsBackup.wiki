# Using custom barcodes in simulation

- **Topic URL:** https://labautomation.io/t/using-custom-barcodes-in-simulation/2137
- **Topic ID:** 2137
- **Total Posts:** 3

---

## [Question #1] corey (@HamiltonBrokeMyBad)
*Posted: 2023-09-11T12:50:53.443Z*

Hey everyone -  
Im trying to build a method that utilizes Barcode IDs to build source & target sequences, but I cant figure out how to use realistic ID’s instead of the default “Barcode01” IDs that are automatically generated in simulation mode. Is there a best practice for this? Im using the easyBlood autoload library for sample loading and scanning, if that helps. Thanks y’all!

---

## [Reply #2] hoai nguyen (@chips-a-hoai)
*Posted: 2023-09-11T17:01:42.439Z*

just have it ask for a barcode input file when it detects the Run Control is in simulation mode.

---

## [Reply #3] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-09-11T17:13:18.206Z*

While the default barcode assignment for racks and positions during simulated ML\_STAR load steps cannot be overridden within the step, you can absolutely assign desired custom barcode data by overwriting the default barcode values after the step.

For simulated runs, I typically add in a block of code right after a load step to assign simulated barcode data to the racks and positions of interest. These barcodes are typically read in from a file earlier on in the run and stored in an array. See the example code below:

[![image](images/2137_001_0f7c8bf5011eff809dc8194262c68b49b21f93d0_2_690x290.png)

image1358×572 146 KB](images/2137_001_0f7c8bf5011eff809dc8194262c68b49b21f93d0_2_690x290.png "image")

There are a few different functions that facilitate assignment of barcode data to racks and containers, but I recommend using the ‘Set Labware Barcode’ step of the data handling steps shown above. These steps can be added to your method editor toolbox similar to smart steps.

[![image](images/2137_002_b99c6989fc7aaa79b3ab98d1ac903f64ffeec517_2_690x194.png)

image1055×298 26.9 KB](images/2137_002_b99c6989fc7aaa79b3ab98d1ac903f64ffeec517_2_690x194.png "image")

This step is my preference as it can be parameterized to set barcodes by either labware and position ID data, or by sequence position. It also allows for barcode assignment of data to both rack and position/container labware levels. Once barcode data is applied using the step, it will overwrite whatever barcode data is currently assigned to the rack or container of interest, and update the sample tracking database.

See below examples of how the step can be parameterized by both labware and sequence data, and for rack and position labware levels:

Assign barcode by **labware data** (rack ex on LHS, position ex on RHS):  

[![image](images/2137_003_185cc822ce0063648c7c1f1f394c18900b85081e.png)

image1001×568 15 KB](images/2137_003_185cc822ce0063648c7c1f1f394c18900b85081e.png "image")

Assign barcode by **sequence position** (rack ex on LHS, position ex on RHS):  

[![image](images/2137_004_f104611855158dd09c49b346de5e2a581fe47a9d.png)

image1000×568 16.1 KB](images/2137_004_f104611855158dd09c49b346de5e2a581fe47a9d.png "image")

Note that racks typically have numerous child containers/positions, so it is only necessary to define the rack barcode once. If the rack barcode is assigned again for a different position within the same rack, the rack barcode will be overwritten.

Hope this helps. Thanks.

-Nick

---
