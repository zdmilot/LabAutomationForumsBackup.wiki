# VENUS Questions!

- **Topic URL:** https://labautomation.io/t/venus-questions/314
- **Topic ID:** 314
- **Total Posts:** 139

---

## [Question #1] Samuel Mohler (@smohler)
*Posted: 2022-09-09T20:43:25.371Z*

Since we seem to have just an amazing live support line from the dilligent question answering and uploads from [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) and [@WilliamCham\_Hamilton](/u/williamcham_hamilton) figured we could have a one off thread for random VENUS questions. I’ll go first!

[![Screen Shot 2022-09-09 at 4.40.48 PM](images/314_001_48c757793bf190ae420956e1440bdf4bdd0e53ac_2_473x500.png)

Screen Shot 2022-09-09 at 4.40.48 PM502×530 102 KB](images/314_001_48c757793bf190ae420956e1440bdf4bdd0e53ac_2_473x500.png "Screen Shot 2022-09-09 at 4.40.48 PM")

In the method editor tab there is a mysterious option that allows one to add parameters similar to how you add parameters to sub-methods. It looks like you define them to the main() function though. But how do I use this? Is it possible for me to invoke entire methods with parameters and where do I do that?

---

## [Reply #2] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2022-09-09T21:11:08.963Z*

Hello [@smohler](/u/smohler),

I actually haven’t used that specific option from the menu before, but it does appear to do nothing more than open the **Method** **Parameters** for the main **Method** tab (rather than any of the **Submethods**), which is the same thing as right clicking the **Method** tab and selecting **Edit**. Parameters assigned to the Method itself are only used by Workflows (Scheduler software/add-on) to be able to pass values into the individual instance of a scheduled Method.

There may be some other uses for Method parameters that I am unaware of, probably based on some less used features (e.g. Activity/Action Editor view!) but I cannot currently think of any. I also do not believe that these parameters can be populated using a command line execution of Run Control, as I do not see that as an example in our Run Control Command Line Options Help (C:\Program Files (x86)\HAMILTON\Bin\HxRunEnu.chm).

In short, that feature allows you to create your Method as a component of a larger workflow, which in most cases would require some kind of information to be passed in and out for multiple instances of the same Method running in a scheduled environment.

~ William

---

## [Reply #3] Li (@Automation)
*Posted: 2022-09-19T20:45:45.068Z*

Thank you for opening this thread. I will start the 2nd question:  

[![image](images/314_001_cbbfbc6e0c51535e712b3f7dc3eb5d83c145385b_2_491x500.png)

image758×771 145 KB](images/314_001_cbbfbc6e0c51535e712b3f7dc3eb5d83c145385b_2_491x500.png "image")

  
Is the “mix position” relative to the well bottom? I tried several values, but it always mixes at the bottom of the well. Any suggestions? [@WilliamCham\_Hamilton](/u/williamcham_hamilton) [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)

---

## [Reply #4] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2022-09-19T20:49:52.927Z*

Hello [@Automation](/u/automation),

It is relative to the current position of the tip, additive to the Dispense Submerge Depth. If you have LLD enabled and a submerge depth of 2mm, a mix position of 2 will cause the mix to occur at 4mm from the surface of the liquid.

~William

---

## [Reply #5] Li (@Automation)
*Posted: 2022-09-19T20:55:09.272Z*

Thank you for your quick reply! I am using fixed height without LLD. If disp height is 3mm from bottom, a 2m mix position will make it at 1 to bottom or 2+3=5mm from bottom? [@WilliamCham\_Hamilton](/u/williamcham_hamilton)

---

## [Reply #6] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2022-09-19T21:34:06.985Z*

Mix position would always go deeper into the well, unless you are using a negative value. So Fixed Height 3mm + Mix Position 2mm = Mix at 1mm from bottom of the well. I’m not 100% certain it uses this parameter at all if it’s a fixed height, though - I would suggest a quick test with an Aspiration using a Fixed Height of 20mm and a Mix Position of 10mm without actually placing a plate there (physically) and confirm whether or not it “mixes” at 10mm before moving back up to 20mm for the Aspiration.

~William

---

## [Reply #7] Li (@Automation)
*Posted: 2022-09-21T18:18:24.684Z*

Hi [@WilliamCham\_Hamilton](/u/williamcham_hamilton) To pierce a foil sealed plate using channels, which single step do you recommend to use: Aspirate or Move to Position or doesn’t matter? I also am wondering if Hamilton has a demo method to start with. Thanks!

---

## [Reply #8] Benjamin Wohl (@benjaminwohl)
*Posted: 2022-09-21T19:38:15.570Z*

Regarding the mixing position, i am 90% sure it is completely ignored for fixed heights.

Regarding the piercing, i have previously used a zero volume aspiration step. Just make sure you use a liquid class without air gap, and over-aspirate to prevent any plunger movement. I think the move to position should work as well, but haven’t tried that in this context.

Fyi if you want to reduce the z speed during the piercing you can use PXAAzv firmware command. Any value below 12000 will slow it down. E.g PXAAzv06000 for half speed. Remember to set it back to it’s default afterwards: PXAAzv12000  
I would also recommend putting it in the OnAbort tab.

PS: use firmware commands at you own risk and only if you know what you are doing!

---

## [Reply #9] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2022-09-21T23:04:46.139Z*

Hello [@Automation](/u/automation),

Eric reached out to our team for some piercing details and demo, but much like [@benjaminwohl](/u/benjaminwohl) said, generally I use an **Aspirate** at a fixed height (somewhere slightly below the foil position) rather than **Move to Position**. You can crash and damage the channels much more easily with **Move to Position** over an **Aspirate** command, especially if you’re using **Relative** or **Absolute** values instead of a sequence, so I would not advise using that step if possible.

Edit: Discovered Eric had already made the request for a demo method internally

~ William

---

## [Reply #10] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-22T12:51:46.543Z*

Yeah, there are several approaches depending on the seal type and other things to consider so I wanted to take some time to gather consensus internally and provide good examples.

Generally speaking, the piercing is one step to consider and another step is ensuring proper pipetting after the seal has been pierced. The problem we run into is if you pierce and then try to aspirate, the tip could close the hole in the seal, then the pressure makes it challenging for the air displacement pipettor to do its job. So, venting using a specialized tip or by piercing twice (offset and then center) or considering pre-slit seals may be needed.

Another critical thing to consider is preventing the lift-up of the plate after piercing and pipetting. The tips can catch on the pierced seal and pick up the plate. During subsequent movement, this can cause some damage to your liquid handler.

So to summarize:

- [Use piercing tips](https://www.hamiltoncompany.com/automated-liquid-handling/consumables/platform-consumables/coreii/piercing-co-re-tips)
- Pierce twice
- Use pre-slit seals if applicable
- Use plate downholder such as the MultiFlex Fixation Frame P/N: 188313

[![MFX_FixationFrame](images/314_001_758aa772d517120468cc6027a6070d6f09bab757_2_690x258.png)

MFX\_FixationFrame1415×531 358 KB](images/314_001_758aa772d517120468cc6027a6070d6f09bab757_2_690x258.png "MFX_FixationFrame")

Please refer to section 2.6.9 of the [operator’s manual](https://download.hamiltonsupport.com/wl/?id=TCayryF37M15oDglpbwt6iiPYekHymoq) for more info.

---

## [Reply #11] bowlineknot (@bowlineknot)
*Posted: 2022-09-26T19:20:48.923Z*

New question:

~~Can you customize the icons for the functions of a custom library? If so, how?  ~~
~~For example, we typically see the green arrows.  ~~
~~![image](images/314_001_ce9c77225f810d12f63be5433359edcc73642f56.png)~~

---

## ~~[Reply #12] hoai nguyen (@chips-a-hoai)~~
*Posted: 2022-09-26T20:13:24.311Z*

~~it’s the .ico//.bmp file. you just have to name those files the same as your method and it has to be in the same method folder i believe.~~

---

## ~~[Reply #13] bowlineknot (@bowlineknot)~~
*Posted: 2022-09-26T21:07:27.205Z*

~~Thanks for the info. As you said, it looks like this on a given Hamilton library:  ~~
~~![image](images/314_001_a24200aad3581057817e9e0309faebb5e9f88083.png)~~

~~Any recommendations for a tool to create this .ico and .bmp files for the icons?~~

---

## ~~[Reply #14] Samuel Mohler (@smohler)~~
*Posted: 2022-09-26T21:22:58.475Z*

~~You can just import to MS Paint and save as a.bmp that is 25x25 pixels~~

---

## [Reply #15] Samuel Mohler (@smohler)
*Posted: 2022-09-28T18:14:43.815Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) or [@WilliamCham\_Hamilton](/u/williamcham_hamilton)

Why is it when I engage Load Carrier (Single Step) for a tip carrier the auto load barcode doesn’t engage, but when use it on a Plate Carrier the barcode reader engages?

By engage I mean the top reader turns horizontal. The vertically oriented reader will reader the barrier barcode just fine.

---

## [Reply #16] bowlineknot (@bowlineknot)
*Posted: 2022-09-28T18:26:13.785Z*

there should be a carrier properties that tells the autoloader if it needs to orientate horizontal or vertical to read the barcode.  
![image](images/314_001_0a25d00a24b7b6ee021d2e59c939d6290859d617.png)

---

## [Reply #17] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-28T18:27:06.057Z*

It has to do with the labware specific properties associated with the carrier. The default TIP\_CAR\_480\_A00 definition has barcode reading disabled by default. If you used the TIP\_CAR\_480BC\_A00 definition instead, the barcode reading is enabled. The labware definitions are the same apart from the labware specific properties the barcode reading is enabled and set to read horizontally. For more info on such properties, refer to section 10.4 of the programmer’s manual.

[![LabwarePropertiesBC](images/314_001_e1dc77a5d7faa359b1faee3a057e115f178f469c.png)

LabwarePropertiesBC823×348 13.7 KB](images/314_001_e1dc77a5d7faa359b1faee3a057e115f178f469c.png "LabwarePropertiesBC")

---

## [Reply #18] Samuel Mohler (@smohler)
*Posted: 2022-09-28T18:29:55.861Z*

Amazing. Such faster support!

---

## [Reply #19] Samuel Mohler (@smohler)
*Posted: 2022-09-29T17:45:46.364Z*

SQL Command Question:

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)  
[@WilliamCham\_Hamilton](/u/williamcham_hamilton)  
[@DanHartman\_Hamilton](/u/danhartman_hamilton)  
[@NickHealy\_Hamilton](/u/nickhealy_hamilton)

So I have a .xls file with the following example content.

| ID | Barcode | Config | Type | Volume | cLLD | Filtered | Sterile | NTR |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 235260 | C:\Program Files (x86)\HAMILTON\Labware\ML\_STAR\TIP\_50ul\_L.rck | Standard | 50 | Yes | Yes | Yes | No |
| 29 | 235261 | C:\Program Files (x86)\HAMILTON\Labware\ML\_STAR\STF\_L.rck | Standard | 300 | Yes | Yes | Yes | No |
| 44 | 235872 | C:\Program Files (x86)\HAMILTON\Labware\ML\_STAR\LT\_L.rck | Standard | 10 | Yes | No | Yes | No |

The types of **Barcode** and **Config** are both `string`

Now how can I use an SQL command to open up this file and get the Config field on a match of the Barcode field. Imagine a function

MagicSQL(“235261”) = “C:\Program Files (x86)\HAMILTON\Labware\ML\_STAR\STF\_L.rck”

---

## [Reply #20] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-29T19:13:40.148Z*

In VENUS, SQL commands can be entered as a command string in the File: Open step.

[![SQL_CommandString](images/314_001_e41794452a1d7b10ce85e3e3fd07cc097cf47415.png)

SQL\_CommandString524×591 32.4 KB](images/314_001_e41794452a1d7b10ce85e3e3fd07cc097cf47415.png "SQL_CommandString")

The help option in the File: Open command provides several examples of pertinent SQL statements. ​I also uploaded an example method [here](https://download.hamiltonsupport.com/wl/?id=tbrPMBXgdJx76QYrrLhdBYWquOqROpYN) that provides several use cases.

---

## [Reply #21] hoai nguyen (@chips-a-hoai)
*Posted: 2022-09-29T19:15:29.213Z*

Select \* FROM “sheet” WHERE Barcode = “235261”;

---

## [Reply #22] Max Gildemeister (@max_gildemeister)
*Posted: 2022-10-03T17:15:40.989Z*

Hello all! I’m curious whether there are any settings to control iSWAP motion profiles. I’m hoping to use it to move resin plates from drain positions onto elution plates, but each transfer involves a rapid 360-degree swinging motion. I’d like to avoid cross contamination by droplets from the bottom of the plate and just have the gripper move slowly and directly over without all this swinging around. Any solutions?

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) [@WilliamCham\_Hamilton](/u/williamcham_hamilton) [@MarekRybka\_Hamilton](/u/marekrybka_hamilton) [@NickHealy\_Hamilton](/u/nickhealy_hamilton)

---

## [Reply #23] Stefan Golas (@Stefan)
*Posted: 2022-10-03T18:14:06.812Z*

~~I have used firmware commands to slow-down the iSWAP for the purpose of transferring cells on a plate (very sensitive!) to and from an incubator.~~

~~This looks roughly the same in Venus and PyHamilton, essentially you send FW commands to slow down the iswap, move the plate with the same command you usually use, and then send FW commands to return the iswap to normal speed. Here is some PyHamilton code that does that:~~

~~```~~
~~slow_iswap_command_list=[{'FirmwareCommand':'R0AA','FirmwareParameter':'wv10000'},~~
~~                         {'FirmwareCommand':'R0AA','FirmwareParameter':'wr020'},~~
~~                         {'FirmwareCommand':'R0AA','FirmwareParameter':'tv10000'},~~
~~                         {'FirmwareCommand':'R0AA','FirmwareParameter':'tr020'},~~
~~                         {'FirmwareCommand':'C0AA','FirmwareParameter':'xe1/1'},~~
~~                         {'FirmwareCommand':'R0YR','FirmwareParameter':'yv1000'},~~
~~                         {'FirmwareCommand':'PXAA','FirmwareParameter':'yr1'},~~
~~                         ]~~

~~normal_iswap_command_list=[{'FirmwareCommand':'PXAA','FirmwareParameter':'yr4'},~~
~~                         {'FirmwareCommand':'R0YR','FirmwareParameter':'yv5000'},~~
~~                         {'FirmwareCommand':'C0AA','FirmwareParameter':'xe4/1'},~~
~~                         {'FirmwareCommand':'R0AA','FirmwareParameter':'wv55000'},~~
~~                         {'FirmwareCommand':'R0AA','FirmwareParameter':'wr170'},~~
~~                         {'FirmwareCommand':'R0AA','FirmwareParameter':'tv45000'},~~
~~                         {'FirmwareCommand':'R0AA','FirmwareParameter':'tr145'},~~
~~                         ]~~

~~def firmware_command(ham_int, firmware_command_list):~~
~~    cid = ham_int.send_command(FIRMWARECOMMAND, FirmwareCommandList=firmware_command_list)~~
~~    ham_int.wait_on_response(cid, raise_first_exception=True, timeout=120)~~

~~def slow_iswap_firmware(ham_int):~~
~~    firmware_command(ham_int, slow_iswap_command_list)~~

~~def normal_iswap_firmware(ham_int):~~
~~    firmware_command(ham_int, normal_iswap_command_list)~~
~~```~~

You can just use the send firmware function with these exact strings in Venus, you don’t have to use PyHamilton here.

---

## [Reply #24] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2022-10-03T18:43:11.645Z*

Hello [@max\_gildemeister](/u/max_gildemeister),

A Firmware Command can be utilized to reduce/eliminate the iSWAP “dance” but this also disables part of the collision control, so depending on the location you are moving to/from, you may crash the iSWAP. For example, in an instance where we were gripping a piece of labware from the right side and then transporting it to a device to the left side of the instrument with minimal “dance” movements, we had to use the following parameters to avoid having the iSWAP run into the back plexi:

[![GetPlateComplexMovements](images/314_001_cf801e91eddba91c0c921c99d3e2873a2ec0705f.png)

GetPlateComplexMovements479×540 15.9 KB](images/314_001_cf801e91eddba91c0c921c99d3e2873a2ec0705f.png "GetPlateComplexMovements")

![PlacePlateComplexMovements](images/314_002_aa86fa7ed53f878a858f3a9290b1f646b09fd0ea.png)

The exact parameters you may need for this transport depend on where you are starting/ending and the orientation you want to use, so unfortunately I do not have a universal set of values for you.

The Firmware Command itself should be set right before the transport and changed back (reset) immediately after the transport. No other steps should occur in the middle of the transport.

Disable iSWAP Folding:  
![2022-10-03_11-35-39](images/314_003_ce288e7585fd48ea440f1a317d495fca8528017f.png)

Now you would perform your Get Plate and Place Plate commands (Single Steps recommended - Gold/Smart Steps have not been tested by my team in this scenario).

Enable iSWAP Folding:  
![2022-10-03_11-35-59](images/314_004_d98f3028ad091f13c9866994088774f7d8e96ab6.png)

As with all Firmware Commands, this is a “use at your own risk” scenario and if used improperly could cause damage to the instrument, so please utilize with the utmost caution.

~William

---

## [Reply #25] Li (@Automation)
*Posted: 2022-10-04T15:36:54.944Z*

[@WilliamCham\_Hamilton](/u/williamcham_hamilton) I have been wondering about the iSWAP dancing too. So your answer to max\_gildemeister helped me as well. Having this forum is such a great idea! My new question is which tip or tips core head uses for liquid level detection? Have some missed wells in a run and I think that’s the cause. Thanks!

---

## [Reply #27] Max Gildemeister (@max_gildemeister)
*Posted: 2022-10-04T16:05:48.701Z*

[@Automation](/u/automation) I can say I’ve seen LLD fail after removing contaminated sample from well A12…

---

## [Reply #28] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-10-04T17:47:16.170Z*

For the CO-RE 96 Probe Head, the A1 and B2 channels are electrically connected, so whichever of those two channels connects with the fluid will trigger cLLD on that corner. The same goes for G11 and H12. So, there are cLLD signals from only 2 sources for the FW to be processed.

By default, whichever pair detects the liquid first determines the aspiration height. You can change the setting via a firmware command to be only one pair, or the other pair, or both.

[![image](images/314_001_6338050b1315b53b21b53014f105ca1bfd986d8e.png)

image1009×149 9.26 KB](images/314_001_6338050b1315b53b21b53014f105ca1bfd986d8e.png "image")

Please note: channel 0 refers to A1/B2; channel 1 refers to G11/H12.

The default value for lm is 2. So if you program an aspiration with the 96 Head normally in VENUS, the cLLD is detected as soon as Channels A1/B2 or G11/H12 are in the liquid. If you want to use a different algorithm mode, you have to send a Firmware command to change the parameter lm. For example, send command “H0AA” with Parameter “lm3”. This command has to be sent within the method before the aspiration step.

![image](images/314_002_58e1876016c09b28a902009736ab32d5da7707d9.png)

This setting will be active until you send a new FW command with a different value for lm. Also, as soon as the instrument is switched off, the default value for lm will be active again (lm2).

---

## [Reply #29] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-10-04T17:53:03.772Z*

Long story, short though, you need to be mindful when using cLLD and the 96 Probe Head. If the liquid in wells A1, B2, G11, or H12 are higher than the other wells, then you risk aspirating too high and not transferring liquid in the other wells.

---

## [Reply #30] hoai nguyen (@chips-a-hoai)
*Posted: 2022-10-04T20:41:42.644Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) Is it possible to open two .csv and perform a SQL join between the two files? Or would I need to use an excel file for this purposes? Thanks.

---

## [Reply #31] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-10-04T22:42:36.700Z*

~~[@chips-a-hoai](/u/chips-a-hoai) If the intention is to merge the contents of two existing csv files into a new csv file, this can be done without a SQL command altogether. Instead, because of the simple underlying formatting of a csv file, you can use VENUS to process a csv file as an ASCII file, where it will process the raw data, per the schema of the csv file. So instead of an excel formatted table, the data fields are processed as comma delimited strings.~~

~~![image](images/314_001_e1172c9c46ff1edabf34c21fcb45743f213327dc.png)~~

~~Here is a snip of a very simple test method that would accomplish the general approach. This will handle csv files with varied numbers of columns, without needing to redefine the table schema contents, as per typical VENUS file open commands, which must match and expected schema of headers and contents.~~

~~[![image](images/314_002_dff8fd5a408d22037c8f9633ca396e62b6e4498f.png)~~

~~image853×693 52.5 KB](images/314_002_dff8fd5a408d22037c8f9633ca396e62b6e4498f.png "image")~~

~~You would just use any preferred means of populating the variables for the various file paths with actual desired paths.~~

~~Use the general file open commands under open mode ASCII for the two files you wish to read from and merge, and the new file you want to create. Use can use Append mode for all files.~~

~~![ASCII file open](images/314_003_b061162e314ffb6ae7d7c169fd3c1ff3ad3c7f95.png)~~

~~Without additional preprocessing or data criteria, this approach would generally assume that you are merging tables of equal size (rows), so loop over one of the source files.~~

~~[![Read file loop](images/314_004_7202c454b1c855217709d9767dacc946bcd32622.png)~~

~~Read file loop675×715 10.2 KB](images/314_004_7202c454b1c855217709d9767dacc946bcd32622.png "Read file loop")~~

~~Once you have obtained your comma delimited data strings (read/write parameter from the file open command) by reading both of the source files, you can split the strings based on the comma delimiter into an array, where each element of the returned array would correspond to the data contained in the cell of the original csv. Note that this technique will force variable types for all data variable to string type, if they weren’t already. This function is found in the string library, which can be obtained by installing the HSLExtensions library linked by [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) in the VENUS libraries thread.~~

~~[![Split](images/314_005_9567cd58ff0555a7a9d88a0699070342fc629d81.png)~~

~~Split833×343 14.9 KB](images/314_005_9567cd58ff0555a7a9d88a0699070342fc629d81.png "Split")~~

~~Once you have generated both arrays, you can merge them into a single array in the order of your choosing using the array concatenation function of the Array library. Again, this library will install when installing HSLExtensions.~~

~~[![Array concat](images/314_006_cf404404a48301a24e966144d97f8e997b16adf9.png)~~

~~Array concat871×504 21 KB](images/314_006_cf404404a48301a24e966144d97f8e997b16adf9.png "Array concat")~~

~~Finally you can convert this array of merges data back to a comma delimited string, using the join with delimiter function present in the string library. Return this variable as the read/write variable of your new file.~~

~~[![Join](images/314_007_26291435c9e8be66e2767823fa07d064048d3d24.png)~~

~~Join895×526 24 KB](images/314_007_26291435c9e8be66e2767823fa07d064048d3d24.png "Join")~~

~~Since we are processing as ASCII, use the HSLString library (a different string processing library that installs default with VENUS) to concatenate a “\n” to your write variable, before writing your merged data to your file. This will prompt a new line for the next write event (row).~~

~~[![Concat string](images/314_008_0a94682a32c7241bc1df6817bdb592e30b076bfc.png)~~

~~Concat string863×276 13.5 KB](images/314_008_0a94682a32c7241bc1df6817bdb592e30b076bfc.png "Concat string")~~

~~This will yield a csv merged file. Hope this helps!~~

---

## [Reply #32] Jason DesRosiers (@JDesRo)
*Posted: 2022-10-05T12:47:37.811Z*

~~When sending firmware commands that edit movement speed parameters it is important to note, that if the system is shut off before the parameters are switched back, the system will retain this modified value when switched back on. This is not uncommon for the Iswap to have a bad pickup for one reason or another and the user shuts off the power to avoid a crash. I’ve also seen this with people modifying the X-arm travel speed which you can imagine would also be a pretty big issue. Edit: Also note that this is only the case with **“SOME”** of the parameters that can be changed.~~

~~I would recommend that any method that uses these types of firmware commands also has a check on startup of the method to “verify” that the values are at the default setting and if not the function should reset them.~~

~~Hope this helps!~~

---

## ~~[Reply #33] hoai nguyen (@chips-a-hoai)~~
*Posted: 2022-10-05T14:46:11.130Z*

Thanks Nick.  
I guess I should have clarified my question. I was looking for an option to perform a SQL INNER JOIN between two .csv files. I have have two tables with different values, however, I am only interested in grabbing data that are overlapping.

---

## [Reply #34] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2022-10-05T15:50:39.215Z*

Hello [@chips-a-hoai](/u/chips-a-hoai),

~~I have been able to use **INNER JOIN** for two sheets on the same Excel document, but I don’t think it’s viable for two different CSV files due to the **File:Open** command having to point to one single specific target File - I would have to test further to completely eliminate the possibility using more complex approaches, such as **Connection Strings**. You could possibly read both CSV files, write each to separate sheets of a new XLS file, then run the **INNER JOIN** on that Excel document. Seems a bit of a roundabout way, but it is likely the closest result to your original request.~~

~~Here is a rough example of how I achieved the use of an **INNER JOIN** in an Excel file (please forgive the poor programming practices, this was a quick test ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:") ):~~

~~[![2022-10-05_08-47-04](images/314_001_447f8130f78f4c135bbe7f5b0982e04b6a49300e.png)~~

~~2022-10-05\_08-47-04758×354 23.4 KB](images/314_001_447f8130f78f4c135bbe7f5b0982e04b6a49300e.png "2022-10-05_08-47-04")~~

~~Here is the command string as text:~~

~~**“SELECT [Sheet1$].[ID], [Value1], [Value2] FROM [Sheet1$] INNER JOIN [Sheet2$] ON [Sheet1$].[ID] = [Sheet2$].[ID]”**~~

~William

---

## [Reply #35] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2022-10-06T18:14:54.488Z*

~~Hi all,~~

~~Since it has been brought up for some of the questions here, I wanted to take a moment to further clarify use of FW Commands to overwrite Firmware parameters on STARline instruments. While there are a number of Firmware parameters that are saved and committed to persistent memory instead of volatile memory, most of the commands discussed in this thread **will reset back to default if the instrument is power cycled** and will not persist beyond power loss. This requires a complete loss of power - if the power switch is quickly flicked off and back on or you have a brief “brown-out,” that may not be enough time for the values to be cleared. Just to make sure, we tested the following commands on our end to confirm they are reset after a power cycle:~~

~~Firmware Command: R0AA, Firmware Parameter: wv  ~~
~~Firmware Command: R0AA, Firmware Parameter: wr  ~~
~~Firmware Command: R0AA, Firmware Parameter: tv  ~~
~~Firmware Command: R0AA, Firmware Parameter: tr  ~~
~~Firmware Command: R0AA, Firmware Parameter: gv  ~~
~~Firmware Command: R0AA, Firmware Parameter: gr  ~~
~~Firmware Command: R0AA, Firmware Parameter: zv  ~~
~~Firmware Command: R0AA, Firmware Parameter: zr  ~~
~~Firmware Command: C0AA, Firmware Parameter: xe  ~~
~~Firmware Command: R0YR, Firmware Parameter: yv  ~~
~~Firmware Command: PXAA, Firmware Parameter: yr  ~~
~~Firmware Command: PXAA, Firmware Parameter: yv  ~~
~~Firmware Command: PXAA, Firmware Parameter: zr  ~~
~~Firmware Command: PXAA, Firmware Parameter: zv  ~~
~~Firmware Command: H0AA, Firmware Parameter: yr  ~~
~~Firmware Command: H0AA, Firmware Parameter: yv  ~~
~~Firmware Command: H0AA, Firmware Parameter: zr  ~~
~~Firmware Command: H0AA, Firmware Parameter: zv~~

~~This is an incomplete list, and there are some parameters that won’t reset on a power cycle, mostly in terms of system features, such as MAD or TADM. **It is best practice to reset any and all of these values back to their original values once you are done with that particular behavior in your script**. Relying on a power cycle to reset those values would not be advised, however, if you do power cycle your instrument and still see some of these parameters running at a slowed/accelerated value, it might warrant taking a look through the script to make sure it isn’t accidentally setting these values somewhere unintended.~~

~~Hopefully this helps with troubleshooting efforts if you find yourself running into inexplicable persistence of parameter overwrite calls.~~

~~\~William~~

---

## ~~[Reply #36] Jason DesRosiers (@JDesRo)~~
*Posted: 2022-10-06T21:14:12.556Z*

~~Excellent clarification on the parameters! I modified my post to reflect that persistency is not an issue with every parameter.~~

~~Do you have a deeper explanation as to why some hang around and some do not? Just curious.~~

---

## [Reply #37] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2022-10-07T14:44:27.229Z*

Most likely a design choice on the software and firmware development side. I do not have any details on the engineering involved in the implementation.

---

## [Reply #38] Li (@Automation)
*Posted: 2022-10-11T21:06:01.660Z*

[@WilliamCham\_Hamilton](/u/williamcham_hamilton) [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) I got this error when trying to run Inheco SetTargetTemperature: The error description is: C:\Program Files (x86)\HAMILTON\Library\HSLInhecoTEC\HSLInhecoTECLib.hsl(1127) : left hand side of expression is not a number (0x23 - 0x2 - 0x4)  
And this is line 1127: “o\_strErrorCode = '” + o\_strErrorCode + “'”  
I assume HSL allows string addition because the same scripts work fine in another method. Can you help please?

---

## [Reply #39] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-10-11T21:48:41.370Z*

Can you please provide a pkg of the method as well as a trace file from a run in which the error occurred?

---

## [Reply #40] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2022-10-11T22:13:15.133Z*

Hello [@Automation](/u/automation),

Additionally, can you please provide the version of the Inheco TEC Driver being used?

~ William

---

## [Reply #41] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2022-10-12T14:07:10.051Z*

Hi [@Automation](/u/automation),

~~One of our colleagues confirmed that in one of the newer Inheco TEC libraries the variable used to assign **o\_strErrorCode** within your Method needs to be initialized as an empty string to set the data type before calling SetTargetTemperature.~~

~~[![MicrosoftTeams-image (1)](images/314_001_9fbf9ef4c8c7e16e2c3b6878998f12179ce12bdb.png)~~

~~MicrosoftTeams-image (1)781×488 19.9 KB](images/314_001_9fbf9ef4c8c7e16e2c3b6878998f12179ce12bdb.png "MicrosoftTeams-image (1)")~~

~~Setting your variable to “” (l\_strErrorCode = “”) anywhere in your Method prior to the call would do the job.~~

~~Please let us know if you continue seeing this issue after implementing this.~~

~~\~ William~~

---

## [Reply #42] Li (@Automation)
*Posted: 2022-10-12T19:09:52.032Z*

[@WilliamCham\_Hamilton](/u/williamcham_hamilton) Yes, it worked! Thank you so much!

Another thing I noticed is for Terminate CPAC: as shown below from trace file, it sends commands to controller over 10 times. Is this how it supposed to work? Screenshot is from the method. We have 4 CPACs on this system.

[![image](images/314_001_1dd25bea1c436c4136de30f37582feb3406aeccd_2_690x189.png)

image1018×280 97.6 KB](images/314_001_1dd25bea1c436c4136de30f37582feb3406aeccd_2_690x189.png "image")

HSLInhecoTECLib : StopTemperatureControl - start; i\_intControllerID = 0, i\_intDeviceID = 1  
2022-10-12 14:44:54> LIBRARY: HSLInhecoTECLib : StopTemperatureControl - complete; o\_strErrorCode = ‘’  
2022-10-12 14:44:54> LIBRARY: HSLInhecoTECLib : Terminate - start; i\_blnStopAllDevices = 1  
2022-10-12 14:44:54> LIBRARY: HSLInhecoTECLib : Terminate - progress; Stopping all Inheco TEC device activities!  
2022-10-12 14:44:54> LIBRARY: HSLInhecoTECLib : Terminate - SendCommandToController - error; Sent command ‘1ASE0’: error code ‘3’ detected in response ‘1ase3’, resending command.  
2022-10-12 14:44:55> LIBRARY: HSLInhecoTECLib : Terminate - SendCommandToController - error; Sent command ‘1ASE0’: error code ‘3’ detected in response ‘1ase3’, resending command.  
2022-10-12 14:44:56> LIBRARY: HSLInhecoTECLib : Terminate - SendCommandToController - error; Sent command ‘1ASE0’: error code ‘3’ detected in response ‘1ase3’, resending command.  
2022-10-12 14:44:57> LIBRARY: HSLInhecoTECLib : Terminate - SendCommandToController - error; Sent command ‘1ASE0’: error code ‘3’ detected in response ‘1ase3’, resending command.  
2022-10-12 14:44:58> LIBRARY: HSLInhecoTECLib : Terminate - SendCommandToController - error; Sent command ‘1ASE0’: error code ‘3’ detected in response ‘1ase3’, resending command.  
2022-10-12 14:44:59> LIBRARY: HSLInhecoTECLib : Terminate - SendCommandToController - error; Sent command ‘1ASE0’: error code ‘3’ detected in response ‘1ase3’, resending command.  
2022-10-12 14:45:00> LIBRARY: HSLInhecoTECLib : Terminate - SendCommandToController - error; Sent command ‘1ASE0’: error code ‘3’ detected in response ‘1ase3’, resending command.  
2022-10-12 14:45:01> LIBRARY: HSLInhecoTECLib : Terminate - SendCommandToController - error; Sent command ‘1ASE0’: error code ‘3’ detected in response ‘1ase3’, resending command.  
2022-10-12 14:45:03> LIBRARY: HSLInhecoTECLib : Terminate - SendCommandToController - error; Sent command ‘1ASE0’: error code ‘3’ detected in response ‘1ase3’, resending command.  
2022-10-12 14:45:04> LIBRARY: HSLInhecoTECLib : Terminate - SendCommandToController - error; Sent command ‘1ASE0’: error code ‘3’ detected in response ‘1ase3’, resending command.  
2022-10-12 14:45:05> LIBRARY: HSLInhecoTECLib : Terminate - SendCommandToController - error; Sent command ‘1ASE0’: error code ‘3’ detected in response ‘1ase3’, resending command.  
2022-10-12 14:45:05> LIBRARY: HSLInhecoTECLib : Terminate - SendCommandToController - complete with error; Communication issues with controller 0 !  
2022-10-12 14:45:05> LIBRARY: HSLInhecoTECLib : Terminate - progress; Device 1 @controller 0: Heater stopped.

---

## [Reply #43] ckz (@ckz)
*Posted: 2022-10-13T13:32:47.363Z*

Dispensing volumes between 1 and 300 uL across a 96-DWP from a worklist  
[@NickHealy\_Hamilton](/u/nickhealy_hamilton) [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)

Based on OD600 nm, I want to add diluent to normalize all wells of a 96-DWP to an OD600 of 1.0. I have an excel that generates a worklist of the different values which range from 1 - 300 uL. My goal is to use 300 uL tips for any volume between 51 - 300 uL, and 50 uL tips for any volume 50 uL or less. Since the distribution of these volumes are random, A1 may need 33 uL and B1 may need 243 uL, etc.

I thought about making separate worklists - 1 for 50 uL tips and 1 for 300 uL tips - but that would require the sequence I create for each worklist to skip certain wells. Is there a way to do this, or otherwise accomplish my goal?

---

## [Reply #44] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-10-13T13:36:36.001Z*

Check out [this thread](https://forums.pylabrobot.org/t/tip-handling-for-widely-varying-volumes/496/9) which covers the topic. You can use one worklist and create separate sequences and arrays for each volume/tip set OR use one and sequence and array and pick up a mix of tips you need. While the latter is possible, I prefer the former route as it is a bit more straightforward in regards to programming and you don’t need to do multiple tip pickup steps for each transfer.

I uploaded a [series of examples](https://download.hamiltonsupport.com/wl/?id=al7d0tVXay3S02JuwKajm8hG6PafIS9j) that we use when onboarding new applications specialists that covers arrays and barcoding with different volumes and tip sizes. In the zip, you’ll find a document that describes the setup and a series of exercises that increase in complexity and then example pkgs for each of those steps.

---

## [Reply #45] ckz (@ckz)
*Posted: 2022-10-13T15:07:43.644Z*

Thanks Eric! We’ll try these solutions out

---

## [Reply #46] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2022-10-13T22:44:19.256Z*

Hi [@Automation](/u/automation),

It looks like it was failing to communicate with the TEC controller during the **Terminate** call. After 10 attempts to get a successful response to **Terminate** it gave up and ended its retries. According to the Help File, Error Code 3 is “*Failed to find the controller for the specified ControllerID*”. If you can provide a **trace file** and a **package file** we can see if there appears to be some redundancy in the termination that is causing this or if there is a need to investigate a potential issue in **Terminate**. If you can please let us know which version of the driver you are using, that would be helpful as well.

~ William

---

## [Reply #47] Samuel Mohler (@smohler)
*Posted: 2022-10-14T13:36:01.752Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton), [@WilliamCham\_Hamilton](/u/williamcham_hamilton), [@NickHealy\_Hamilton](/u/nickhealy_hamilton), [@DanHartman\_Hamilton](/u/danhartman_hamilton)

What software are you guys using to create your very lightweight and extremely convenient installers you share. It is a fantastic way to share programs, but I’m curious how to ensure security.

---

## [Reply #48] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2022-10-14T14:30:29.669Z*

Many of our installers are built using Inno Setup Compiler: [Inno Setup](https://jrsoftware.org/isinfo.php). This is typically used in the field and when building custom libraries due to ease of use.

---

## [Reply #49] Samuel Mohler (@smohler)
*Posted: 2022-10-14T14:54:40.993Z*

Ah! Are there any key lines or checks and balances in the inno.iss file Hamilton does uses to ensure security of these installer?

---

## [Reply #50] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2022-10-14T15:19:52.313Z*

We don’t have anything specific built in. We have a template file we use to build them.

For example:  

[![image](images/314_001_a5f79d7c182047e89c16e569c4ab2d0a81a6fda9.png)

image848×237 10.1 KB](images/314_001_a5f79d7c182047e89c16e569c4ab2d0a81a6fda9.png "image")

The remainder of the template only contains the files that are being installed/imported/etc.

---

## [Reply #51] Li (@Automation)
*Posted: 2022-10-14T16:21:19.011Z*

Thank you for your response. The method worked and turned off cooling after 10 re-tries. I’m just wondering if there is a way to get rid of these errors. I’m traveling today. Will get trace file and version number as soon as I’m back.

I also noticed Hamilton listed NGS kit with available methods here : <https://www.hamiltoncompany.com/automation/next-generation-sequencing#kits-and-available-methods>

Is there a plan to make the package files for these kits downloadable? [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)

---

## [Reply #52] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-10-14T16:43:08.359Z*

Not at this time. The methods that have been developed were qualified on specific configurations and are not suitable for widespread distribution. Please reach out to your direct sales and support teams if there are certain methods of interest. If you need help getting in touch with them, just let me know!

---

## [Reply #53] Kalpesh Gupta (@Kalpesh)
*Posted: 2022-10-15T01:24:35.705Z*

We are doing a lot of peircing and we are usign HHS with 3D printed adapter and it works awesome for both 96 and 384 well plate

---

## [Reply #54] Stefan Golas (@Stefan)
*Posted: 2022-10-16T20:18:00.707Z*

Can someone fill me in on how iSWAP complex movement parameters like retract distance and lift-up height work? Are these “collision-safe”, or are they like firmware commands in that there is collision potential? Thank you.

---

## [Reply #55] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-10-17T12:31:01.917Z*

They’re more like firmware commands and there is the possibility of collision. So if you use a complex movement with an integration such as a stacker or handoff where there is a cutout in the plexi, the system won’t know there is a shelf or obstruction above it. You have the define the proper retract and lift-up height to avoid any obstacle.

---

## [Reply #56] Stefan Golas (@Stefan)
*Posted: 2022-10-17T13:40:38.321Z*

Ok, thanks!

---

## [Reply #57] Max Gildemeister (@max_gildemeister)
*Posted: 2022-10-17T16:51:38.437Z*

Hello [@NickHealy\_Hamilton](/u/nickhealy_hamilton) [@DanHartman\_Hamilton](/u/danhartman_hamilton) [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) [@WilliamCham\_Hamilton](/u/williamcham_hamilton),

Do any of you know how to fix the following HSL syntax error?  

[![syntaxerror](images/314_001_24f3e3d00fa5aaeef31c90a203e90ad51ddf6044_2_690x40.png)

syntaxerror1278×75 15.7 KB](images/314_001_24f3e3d00fa5aaeef31c90a203e90ad51ddf6044_2_690x40.png "syntaxerror")

The HSL line it’s referring to is the last one in the file:  

[![hslcode](images/314_002_acc5976f070e7de89afde9991c2d25d1559a9e17_2_690x24.png)

hslcode2281×81 15.6 KB](images/314_002_acc5976f070e7de89afde9991c2d25d1559a9e17_2_690x24.png "hslcode")

---

## [Reply #58] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-10-17T22:06:42.766Z*

~~[@max\_gildemeister](/u/max_gildemeister) - If you have checksum verification disabled, you should be able to delete that line (the last line of the HSL file is the checksum) and save. When reopening via HSL editor, the checksum should be automatically recreated and updated.~~

~~Checksum verification can be toggled via the security settings in your system configuration editor  ~~

~~[![image](images/314_001_5d31cf153aecb49e2d1a1081361dc533db8df198_2_690x172.png)~~

~~image1217×304 67.7 KB](images/314_001_5d31cf153aecb49e2d1a1081361dc533db8df198_2_690x172.png "image")~~

---

## [Reply #59] Yass (@Yass)
*Posted: 2022-10-19T15:45:05.912Z*

Hi,  
I have a question about the Executor Object in HSL. I’ve seen that code in a library provided by Hamilton :

`function GetWorkflowDuration() variable  
{  
object executor;  
object scheduler;  
variable workflowStart(0);  
variable workflowEnd(0);  
variable workflowLeft(0);  
variable workflowRight(0);

```
**executor = GetExecutorObject();**
```

\*\*

> executor.GetObject2(“{C2D3E204-F6B4-4F7C-A03F-254FAF2260DB}”, scheduler);\*\*

scheduler.GetWorkflowDuration(workflowStart, workflowEnd, workflowLeft, workflowRight);  
return(ToSeconds(workflowEnd - workflowStart));  
}`

I wonder if you have documentation on that piece of code and if there’s a way to know more about it. My idea would be to retrieve the task specific starting time and ending time when scheduling a process. (and not only the final workflow duration).  
PS : I’m using the venus dynamic scheduler.

Thank you,

---

## [Reply #60] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-10-19T16:49:10.953Z*

[@Yass](/u/yass) - I have not seen this function or library before. Could you please provide more info on this library you are referring to?

---

## [Reply #61] Yass (@Yass)
*Posted: 2022-10-19T16:59:55.640Z*

Sure,  
It’s a library that was provided by our Hamilton field application engineer.  
here’s the full code :

```
private function ToSeconds(variable date) variable
{
	object	scriptControl;
	variable strDate;

	strDate = FStr(date);
	scriptControl.CreateObject("MSScriptControl.ScriptControl");
	scriptControl.Language = "VBScript";

	return(scriptControl.Eval("Second(" + strDate + ")") +
			60 * scriptControl.Eval("Minute(" + strDate + ")") +
			3600 * scriptControl.Eval("Hour(" + strDate + ")"));
}
private function DateDifference(variable date1, variable date2) variable
{
   object scriptControl;
   variable strDate1;
   variable strDate2;

   strDate1=FStr(date1);
   strDate2=FStr(date2);
   scriptControl.CreateObject("MSScriptControl.ScriptControl");
   scriptControl.Language="VBScript";

   return(scriptControl.Eval("DateDiff(\"s\","+strDate1+","+strDate2+")"));
}
// Returns the workflow duration in seconds.
function GetWorkflowDuration() variable
{
	object executor;
	object scheduler;
	variable workflowStart(0);
	variable workflowEnd(0);
	variable workflowLeft(0);
	variable workflowRight(0);

	executor = GetExecutorObject();
	executor.GetObject2("{C2D3E204-F6B4-4F7C-A03F-254FAF2260DB}", scheduler);
	scheduler.GetWorkflowDuration(workflowStart, workflowEnd, workflowLeft, workflowRight);
	return(ToSeconds(workflowEnd - workflowStart));
}
```

It has only this function that gives the workflow total scheduled duration (very useful). From my understanding it’s creating an Executor object from a registry key. When I look up that registry key I see that it’s linked to VenusScheduler.  
But I honestly have no idea how the registry key was found nor how the object works or if there’s other objects available.

Yassine

---

## [Reply #62] Yass (@Yass)
*Posted: 2022-10-19T22:30:31.655Z*

Hi, I’ll respond to my own post in case it helps someone.  
I’ve realized they are just COM interfaces exposed, so we can view the interfaces with an OLE viewer software and get access to the list of available methods.  
Thanks,

---

## [Reply #63] Gareth Price (@Gareth)
*Posted: 2022-10-20T12:59:13.717Z*

Ah people have experience with the schedulers in venus! I’d like to do more with this, do you have any documentation/examples or anything you use to work with them? The help with the functions aren’t the clearest…

---

## [Reply #64] Ben (@ben)
*Posted: 2022-10-20T15:39:19.888Z*

Amazing thread! [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) - how to we perform firmware upgrades? We’re running into this error on a couple STARlets we got at auction & can’t get them to run via Hamilton Run Control due to this error: (it still executes direct firmware commands with no issues)

[![2](images/314_001_dec8d7922e901d704383656b3cfb714bceb2cc04_2_689x123.png)

21293×232 20.8 KB](images/314_001_dec8d7922e901d704383656b3cfb714bceb2cc04_2_689x123.png "2")

```
Firmware check failed at modul Main module. version on instrument is 6.1S B 2009-03-25 (0x29 - 0x1 - 0x9)
```

---

## [Reply #65] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-10-20T16:32:45.399Z*

You can reach out to the Hamilton Service Hotline at 1-800-527-5269 or [roboticservice@hamiltoncompany.com](mailto:roboticservice@hamiltoncompany.com) to determine what support we can provide. We do not provide firmware or upgrades free of charge and without the oversight of trained personnel. Uploading incorrect or incompatible firmware could damage the system.

---

## [Reply #66] Ben (@ben)
*Posted: 2022-10-20T16:37:36.504Z*

Can we get a link for people alright with damaging their systems? Just so others who google this problem in the future can solve it without asking for help from someone with access to the right files

---

## [Reply #67] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-10-20T16:43:02.060Z*

I’m sorry, but it is not our policy to share firmware as it creates too much risk due to misuse.

---

## [Reply #68] Ben (@ben)
*Posted: 2022-10-20T17:12:51.295Z*

How about sharing copies of Venus 1 or 2 instead of automating your firmware install process? This way nobody is sad they bricked their robot!

---

## [Reply #69] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-10-20T17:18:44.257Z*

See below!

- [VENUS one](https://download.hamiltonsupport.com/wl/?id=GF6KCGe84n2Q4rdIdGEijB9824yNgC5i)
- [VENUS one SP1](https://download.hamiltonsupport.com/wl/?id=H5FopAqnIBQvpX1vKKjRQ3JWb8Jq6JBX)
- [VENUS one SP2](https://download.hamiltonsupport.com/wl/?id=RuYYK6CANO15Bh02MuLtiR5zSg2DUARP)
- [VENUS two](https://download.hamiltonsupport.com/wl/?id=8fir9oaBFj7MTahXWGklSoSquVTGmApP)
- [VENUS two SP1](https://download.hamiltonsupport.com/wl/?id=ZIvjod7Mln2LWyrphuVrWrTh6JpRGjZe)

---

## [Reply #70] Ben (@ben)
*Posted: 2022-10-20T19:23:16.121Z*

This is massive! Highly appreciated [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)

---

## [Reply #71] Gil (@sgils)
*Posted: 2022-11-01T18:00:36.055Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) , Thanks again for all the help here!

I’m working with the HSLJson library, and it seems like my help files are missing the Validate function. Can you please elaborate a bit about the inputs it expect? specifically Schema versions, as well as the outputs (are errors returned as an array or string? it clearly expects a string, but I get a weird return value there saying ‘Can not convert Array to Boolean’)

Thanks!

[![image](images/314_001_53218ddd5f39f4d4812eba89826add6815e8bba9.png)

image1206×286 11.7 KB](images/314_001_53218ddd5f39f4d4812eba89826add6815e8bba9.png "image")

---

## [Reply #72] Benjamin Wohl (@benjaminwohl)
*Posted: 2022-11-01T19:57:29.808Z*

As far as I remember the Json library us just a wrapper for the [Json.net](http://Json.net) class.  
Maybe you can find some information in their documentation:

<https://www.newtonsoft.com/json/help/html/R_Project_Documentation.htm>

---

## [Reply #73] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-11-01T20:21:04.526Z*

[@sgils](/u/sgils) - This function will verify that that contents of a JSON file are of valid structure/syntax per JSON conventions.

**i\_objJSON**: (input) The JSON object returned by the ‘Create’ function required by all of the library functions

**i\_strSchemaFilePath**: (input) This is the full file path (with extension) of the JSON file you want to check

**o\_blnValid**: (output) 1 if the file structure is valid and 0 if not

**o\_strErrorMessages**: (output) A conjoined string of all relevant error descriptions in the event that the file was unable to be read or if the file structure was not valid. This will be a single string variable and not an array

I believe the **return value** of the function will be 6 (int) if there are any issues opening or reading the file contents, irrespective of validity, otherwise 0.

Note that this function does not require the use of the ‘Load’ function prior, as the file will be available via the provided path as a required input. Here is an example of a few lines of VENUS that use this command:  
![image](images/314_001_4feafb42a95aea79380e2c1bb6207347cc1691f7.png)

If you were done with the file at this point, it would also be good practice to release the JSON object.

[This](https://jsonlint.com/) online JSON validator tool performs the same functionality, if you wanted to check the formatting of a JSON file outside of a run. It also contains helpful information regarding JSON formatting requirements, as well as some other general related topics.

Hope this helps!

-Nick

---

## [Reply #74] Gil (@sgils)
*Posted: 2022-11-01T22:15:14.888Z*

Thanks [@NickHealy\_Hamilton](/u/nickhealy_hamilton), this is very helpful. Looks like I had it all wrong - I assumed we validate an already loaded JSON agains a JSON schema (similar to <https://www.jsonschemavalidator.net/> for example).

---

## ~~[Reply #75] Benjamin Wohl (@benjaminwohl)~~
*Posted: 2022-11-02T13:52:03.058Z*

~~Is there a way to send firmware commands without tracing?  ~~
~~I want to send about 160 firmware commands in quick succession (they only pull data) and it takes quite some time for it run, which I think is mainly due to the tracing.~~

---

## ~~[Reply #76] Nick Healy (@NickHealy_Hamilton)~~
*Posted: 2022-11-02T14:12:03.387Z*

~~[@benjaminwohl](/u/benjaminwohl) - The run tracing action of VENUS firmware commands is built in at low levels, and cannot be turned off or disabled. This was likely done to ensure that in cases where custom firmware commands are implemented, it is always visible/documented, as tapping into lower level commands can circumvent measures that protect the system and could cause damage if misused.~~

~~While this is not a typical concern when querying data out of FW, the trace requirement is still applied.~~

~~During runtime, you can close or minimize the trace view to prevent the slowdown caused by the sudden uptick in traces.~~

---

## ~~[Reply #77] Eric Sindelar (@EricSindelar_Hamilton)~~
*Posted: 2022-11-02T14:56:50.904Z*

~~Disabling the Method View in the run control can also help prevent the slowdown during execution.~~

---

## ~~[Reply #78] Benjamin Wohl (@benjaminwohl)~~
*Posted: 2022-11-03T06:46:04.069Z*

I was afraid this would be your answer. I was hoping for something less hands-on during method run.  
Oh well, i will have to live with it. ![:grin:](https://labautomation.io/images/emoji/twitter/grin.png?v=12 ":grin:")

---

## [Reply #79] Samuel Mohler (@smohler)
*Posted: 2022-11-09T18:53:57.653Z*

I’m having trouble using the **Create** function. I just get the error “invalid class string” do I have an outdated JSON library package?

---

## [Reply #80] Max Gildemeister (@max_gildemeister)
*Posted: 2022-11-09T18:56:13.732Z*

For context of the error we’re seeing:  
Running this:  
![image](images/314_001_0449bedd0443e6f727b3a36cd919de5585f3258b.png)  
Gives this error:  

[![image](images/314_002_8b344012164cd565920e84469e078915cbefd577_2_690x32.png)

image2787×132 48.7 KB](images/314_002_8b344012164cd565920e84469e078915cbefd577_2_690x32.png "image")

  
Pointing to:  

[![image](images/314_003_b71c13b040e19f985747c6651bfe27f177ccc043_2_690x441.png)

image1789×1144 211 KB](images/314_003_b71c13b040e19f985747c6651bfe27f177ccc043_2_690x441.png "image")

---

## [Reply #81] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-11-09T19:27:58.180Z*

[@smohler](/u/smohler) [@max\_gildemeister](/u/max_gildemeister) - ‘Invalid class string’ is thrown when VENUS attempts to reference required components that have not been added to the windows registry. Typically, this occurs when attempting to use a library that requires an installer, in addition to the HSL files for the library.

If you imported the HSL, but haven’t run the installer, this will occur. I’ve linked it [here](https://download.hamiltonsupport.com/wl/?id=WZZriRGgaBHrco2aACh7WYvvTcLRsGTt).

This is the latest version, so you may want to delete your current ‘\HAMILTON\Library\HSLJson’ folder first.

---

## [Reply #82] Landon Sturgeon (@sturgeoj)
*Posted: 2022-11-09T21:10:36.676Z*

Hi All,

~~TL;DR - How do you version control your Hamilton methods?~~

~~This might be a duplicate question so let me know and I can remove this reply.~~

~~I was reading up on what I could find online about this topic (really only found this from Color: <https://eventscribe.com/2019/SLAS2019/fsPopup.asp?efp=V0lVQUNFWlA2OTg4&PosterID=175556&rnd=0.770741&mode=posterinfo>) but wanted to know what other people might be doing.~~

~~I was hoping for something like git (where I could create branches, merge, rebase, etc) but so far I’ve only be able to use it for maintaining a linear main branch for methods.~~

---

## ~~[Reply #83] Luke Witt (@LukeWitt)~~
*Posted: 2022-11-10T01:34:44.785Z*

~~In this vein, trying to troubleshoot this error:~~

~~> 2022-11-09 17:29:39> HSLLabwrAccess : \_Method::HSLLabwrAccess::SortSequenceByProbeHeadWithPresort - start; i\_intProbeHeadConfiguration = 1  ~~
> 2022-11-09 17:29:39> SYSTEM : Execute method - error; An error occurred while running Vector. The error description is: C:\Program Files (x86)\HAMILTON\Library\HSLLabwrAccess\HSLLabwrAccess.hsl(1042) : Invalid class string (0x23 - 0x2 - 0x39) ,  
> 2022-11-09 17:29:39> HSLLabwrAccess : \_Method::HSLLabwrAccess::SortSequenceByProbeHeadWithPresort - complete with error; Error while creating the COM object Hamilton.ASW.SequenceSorting. Is this component installed and registered?

Seems like I need to run an additional install but I’ve already run ASW standard. Is there a separate installer for HSLLabwrAccess?

---

## [Reply #84] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-11-10T14:03:17.636Z*

Yes, there is. I have uploaded it to the [Libraries folder](https://download.hamiltonsupport.com/wl/?id=x4h9EWHa4fvXuWnMSqAWYy7wWbUseHLt). [Here](https://download.hamiltonsupport.com/wl/?id=xQoGdYlyLkdArGzXJiUnNVHgn4yCQChU) is the direct link to the HSL Labware Access library.

---

## [Reply #85] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-11-10T14:44:47.991Z*

~~At the same SLAS in 2019, there was a great solutions spotlight talk from a Hamilton customer on [Hamilton Code Management in a Globally Regulated, Multi-Developer Environment](https://eventscribe.com/2019/SLAS2019/fsPopup.asp?efp=V0lVQUNFWlA2OTg4&PresentationID=491167&rnd=0.31246&mode=presinfo). I found an online recording of it [here](https://cnpg.comparenetworks.com/358544-Hamilton-Code-Management-in-a-Globally-Regulated-Multi-Developer-Environment/).~~

~~I hope this helps!~~

---

## [Reply #86] Luke Witt (@LukeWitt)
*Posted: 2022-11-10T17:14:12.405Z*

Thanks Eric! Incredibly helpful as always ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #87] Stefan Golas (@Stefan)
*Posted: 2022-11-10T17:18:33.893Z*

Wow thats incredible. I should really categorize these questions and answers so people can find them easier.

---

## [Reply #88] Landon Sturgeon (@sturgeoj)
*Posted: 2022-11-10T18:35:40.400Z*

This is great! Thank you so much [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)

It’s so good to have a sense of community around Hamiltons (and PyHamilton!) now.

Cheers Everyone!

---

## [Reply #89] hoai nguyen (@chips-a-hoai)
*Posted: 2022-11-10T20:34:17.454Z*

For the Vantage platform, can you use the span-8 channels with tips on the 96-core head? I vaguely remember this couldn’t be done on the STAR platform. Always curious as to why Venus wouldn’t let you perform this operation.

---

## [Reply #90] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-11-10T21:28:47.408Z*

[@chips-a-hoai](/u/chips-a-hoai) - So I can confirm that on VANTAGE I have used MPH commands (tip pickup, aspirate, dispense, tip eject) while the channels had the QCG loaded without issue, though this was on older MPH and 1mL channel firmware.

That is not to say that all combinations of tip/CO-RE accessories and their associated commands would necessarily be allowed while tips are loaded on the MPH, or vice versa. The various scenarios would need to be tested. At the moment, I cannot remember the specific scenarios I have attempted in the past - same with STAR - so I would need to test to confirm.

I doubt VENUS software cares one way or the other, it is likely low level rules programmed into the firmware various modules, which in turn would trigger an error reported by VENUS.

Is there a particular scenario you are after? I will have access to equipment next week and can run a few quick tests, as now my curiosity is piqued.

---

## [Reply #91] hoai nguyen (@chips-a-hoai)
*Posted: 2022-11-10T21:36:53.524Z*

yup, I am trying to basically use the span-8 to aspirate/dispense while i have tips loaded on the 96 core head.  
It helps when you are trying to do multi-task, as I do not want to unload dirty tips on the 96 core head.  
I am just having my fingers crossed that it’s no longer a limitation on the Vantage platform. But I never understood why Venus wouldn’t let you perform that command since the core-96 and span-8 never cross paths (a crash isn’t possible).

---

## [Reply #92] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-11-10T21:44:54.133Z*

I’ll be around a VANTAGE next Monday AM - Ill run a couple tests and get back to you!

-Nick

---

## [Reply #93] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-11-14T16:08:24.045Z*

[@chips-a-hoai](/u/chips-a-hoai) - With current VANTAGE firmware, you are good to go. I ran a variety of tests this morning testing different commands while both the MPH96 and the 1mL channels had tips or CO-RE accessories loaded and did not encounter any issues. These included:

- Pipette with the 1mL channels while the MPH96 had tips loaded
- Pipette with the MPH96 while the 1mL channels had tips loaded
- Pipette with the MPH96 while the QCG was holding a rack
- Get/place a rack while the MPH96 had tips loaded

I cannot guarantee that future VANTAGE firmware module revisions will not include checks preventing any of the above scenarios, but they are currently allowed.

---

## [Reply #94] hoai nguyen (@chips-a-hoai)
*Posted: 2022-11-14T16:14:54.519Z*

amazing! thanks nick!

---

## [Reply #95] Stefan Golas (@Stefan)
*Posted: 2022-11-15T21:16:09.445Z*

“Argument invalid: Complex movement for iSWAP not possible. The labware orientation does not match the iSWAP’s grip direction”

This error occurs when I try to use labware orientation = 1 and complex movement set to True. Any thoughts on what could be going on here?

---

## [Reply #96] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-11-15T21:55:06.444Z*

[@Stefan](/u/stefan) - This is likely due to the grip mode you have set. Complex grip orientation 1 will have the iSWAP grip the labware from the rear of the rack.

![image](images/314_001_d2fb37f4abf121974f6b7cd1c55ce5ebce239c02.png)

If your labware is landscape orientation, then you would want your grip mode set to 1 (grip labware on large side) so your grip mode (and resultant labware orientation) matches the grip orientation.

If the labware you are gripping is portrait, then you’ll need to set grip mode to 0 (grip on small side).

[![image](images/314_002_8e48f638b6a6db661364fed995eeac66cfeeba14.png)

image559×652 18.6 KB](images/314_002_8e48f638b6a6db661364fed995eeac66cfeeba14.png "image")

-Nick

---

## [Reply #97] Stefan Golas (@Stefan)
*Posted: 2022-11-17T18:57:32.594Z*

~~Is there a way to modify liquid class properties programmatically? I am interested in creating a placeholder liquid class that I can write any values I want to and have this used to dynamically apply liquid handling parameters at runtime.~~

---

## ~~[Reply #98] Eric Sindelar (@EricSindelar_Hamilton)~~
*Posted: 2022-11-17T19:20:21.979Z*

~~Yes, you should be able to use the [Liquid Class library](https://download.hamiltonsupport.com/wl/?id=Rl8cnXAzZk5nJ0e4OMJ0QHEKIPLqkJ8H) that is posted to the Libraries folder. It has commands to set parameters for the aspirate and dispense.~~

~~[![image](images/314_001_56fb99c98edbf2fe7a3e1d604c3ff57e8ae2e1cb.png)~~

~~image837×491 23.2 KB](images/314_001_56fb99c98edbf2fe7a3e1d604c3ff57e8ae2e1cb.png "image")~~

---

## ~~[Reply #99] Stefan Golas (@Stefan)~~
*Posted: 2022-11-17T19:20:55.102Z*

~~Awesome thanks!~~

---

## [Reply #100] Luke Witt (@LukeWitt)
*Posted: 2022-11-17T20:40:45.766Z*

~~Working on putting together a deck loading prompt for folks and was wondering if there’s a way to pull the file path for the preview image of the labware from a labware on the deck~~

~~[![image](images/314_001_351bd696d4b1349ac759551e66dfed0a07513832_2_690x200.png)~~

~~image892×259 74.7 KB](images/314_001_351bd696d4b1349ac759551e66dfed0a07513832_2_690x200.png "image")~~

~~Would love to be able to show users exactly what plates they need to put on the deck by adding this picture to a dynamically populated prompt~~

---

## ~~[Reply #101] Kalpesh Gupta (@Kalpesh)~~
*Posted: 2022-11-18T02:21:18.987Z*

~~We use Bitbucket to control them and version them and its very easy to move between them~~

---

## ~~[Reply #102] Benjamin Wohl (@benjaminwohl)~~
*Posted: 2022-11-18T07:25:17.949Z*

~~If I am not wrong then the DeckLoading library does this (might remember it wrong)  ~~
~~They do have a neat trick to lookup Track numbers of where the labware is placed, which I have used for my own loading submethod.~~

~~<https://download.hamiltonsupport.com/wl/?id=x4h9EWHa4fvXuWnMSqAWYy7wWbUseHLt&path=Deck%20Loading%20Instructions%20V6.8%20210802.pkg&mode=grid>~~

---

## ~~[Reply #103] Nick Healy (@NickHealy_Hamilton)~~
*Posted: 2022-11-23T18:56:45.160Z*

~~[@LukeWitt](/u/lukewitt) and [@benjaminwohl](/u/benjaminwohl) - While the deck loading library is useful for many purposes, the generated loading dialogs for the carriers and their associated labware only retrieve the associated images of the carrier, and not the racks. The loading information for the racks is populated dynamically as text for each carrier.~~

~~That being said, I wrapped the code to retrieve the images from racks and templates (carriers) as a separate helper SMT function [here](https://download.hamiltonsupport.com/wl/?id=DJZ6kJeftO9AGW3pLMUSkMeYh5gSGe10). I ensured this works no matter where the image path is specified relative to the rack or template definition.~~

~~Just supply the labware ID of the rack or template, and the function will output the full path of the image file, as long as there is an image specified in the labware definition (otherwise the function returns false).~~

~~[![image](images/314_001_f89152c91ec80d442a1a88d0d7781ac8f38550eb_2_690x335.png)~~

~~image844×410 55.5 KB](images/314_001_f89152c91ec80d442a1a88d0d7781ac8f38550eb_2_690x335.png "image")~~

~~Once the image file path is retrieved, it can be passed as an input parameter to a placeholder image in a custom dialog, to be populated dynamically.~~

~~[![image](images/314_002_95c0365555d918a77dbc4140c94f5b103ffa7e7d_2_690x256.png)~~

~~image1156×430 106 KB](images/314_002_95c0365555d918a77dbc4140c94f5b103ffa7e7d_2_690x256.png "image")~~

~~Hope this helps.~~

~~-Nick~~

---

## ~~[Reply #104] LordNorm (@LordNorm)~~
*Posted: 2022-11-28T19:14:38.429Z*

~~Has anyone ever needed Venus to pull an environment variable from the PC, and if so, is there an easy way to bind this value to a string in Venus? Specifically, we want to add an API key as an env variable on Windows for security purposes, and need to add the key as a request header before sending an HTTP POST command.~~

~~Related to this, does anyone know how to have HSL return the computer name of the machine its running on?~~

~~Any advice appreciated!~~

---

## ~~[Reply #105] Nick Healy (@NickHealy_Hamilton)~~
*Posted: 2022-11-28T23:03:03.836Z*

~~[@LordNorm](/u/lordnorm) - Whenever I need to track variables or parameters from run to run, local to the PC, I will store the values of interest in a file, and read/write to that file at runtime. This is the simplest and most straightforward approach for tracking any variable that exceeds the scope of a run. However, for values stored in the Windows registry, there are other techniques and libraries out there that can interact with Windows to directly achieve some of the specific functionality you are looking for here.~~

~~I am not sure about custom environmental variables, but most or all default Windows environmental variables are stored as values in the Windows registry and there are HSL library functions that can read values from the windows registry. You just need to know the node within the registry that value resides. Note, **I do not recommend dynamically updating registry values through VENUS**. Improper code/use can corrupt your local Windows install and leave you with larger issues than troubleshooting your method. Reading registry values is harmless though, and can be done with the Windows library of HSL extensions (installer [here](https://download.hamiltonsupport.com/wl/?id=NyQVLxtYwC1fZE8cgOzRMgCUlt5DerVH)).~~

~~In the instance of the computer name, that is stored in the registry under the following node:~~

~~[![image](images/314_001_2c93313033a95f806a7d86553441cb3af79aff42.png)~~

~~image929×281 20.2 KB](images/314_001_2c93313033a95f806a7d86553441cb3af79aff42.png "image")~~

~~Using the parameter 3 to specify the root ‘HKEY\_LOCAL\_MACHINE’ (this is documented in the library help file) the GetRegistryValue function of the Windows library can be used as shown below:~~

~~[![image](images/314_002_10ffde92ae99e32438ecdb33e8e1091ce4043227.png)~~

~~image770×143 12.6 KB](images/314_002_10ffde92ae99e32438ecdb33e8e1091ce4043227.png "image")~~

~~Hope this helps!~~

~~-Nick~~

---

## ~~[Reply #106] Me (@luisvillaautomata)~~
*Posted: 2022-11-29T00:59:15.540Z*

~~Is there a DelRegistryValue HSL Library function?~~

~~You know… for funsies.~~

---

## ~~[Reply #107] LordNorm (@LordNorm)~~
*Posted: 2022-11-29T16:09:44.452Z*

~~Awesome! Thanks so much for the reply. Not planning on updating any registry values, just reading custom values stored there.~~

---

## ~~[Reply #108] Nick Healy (@NickHealy_Hamilton)~~
*Posted: 2022-11-29T16:54:29.939Z*

~~To my knowledge, there is not a programmed/available HSL call to delete registry entries. Sorry to spoil the fun.~~

~~-Nick~~

---

## ~~[Reply #109] Benjamin Wohl (@benjaminwohl)~~
*Posted: 2022-11-30T14:10:25.579Z*

~~Thank you Nick, very useful ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")~~

---

## ~~[Reply #110] Fernando (@FEPrecedeBio)~~
*Posted: 2022-12-08T21:00:19.776Z*

~~[@LordNorm](/u/lordnorm) I used scripting in the past inside an HSL code . In this example it will retrieve the value of the PATH defined in the environment~~

~~```~~
~~     objShell.CreateObject("WScript.Shell");      ~~
~~     strValue = objShell.ExpandEnvironmentStrings("%PATH%");       ~~
~~     objShell.ReleaseObject();~~
~~```~~

~~You can define objShell as an Object and strValue outside the HSL  ~~
~~Hope this helps~~

---

## ~~[Reply #111] Stefan Golas (@Stefan)~~
*Posted: 2022-12-16T04:42:20.474Z*

~~Would anyone from Hamilton be able to post the Inheco ODTC library in the libraries folder?~~

![](images/314_001_a655ddcdf9c0b9b1ed48a2d997a607482c5b2c35.png)
[Hamilton](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries&mode=grid)

![](images/314_002_folder.svg)

### [Lab Automation Forums » Hamilton Libraries](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries&mode=grid)

---

## [Reply #112] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-12-16T16:20:28.579Z*

[Here](https://download.hamiltonsupport.com/wl/?id=uqT98tAhn7xP2HKBIJSmJe6vTUe16CJ8) is a download for the ODTC HSL driver. I can ask Eric to add that into the above folder later.

-Nick

---

## [Reply #113] Stefan Golas (@Stefan)
*Posted: 2022-12-16T16:23:53.556Z*

Thank you!

---

## [Reply #114] Landon Sturgeon (@sturgeoj)
*Posted: 2022-12-16T16:35:43.151Z*

Hi All,

TL;DR - How to recover samples in pipette tips after a method aborts?

This might be answered somewhere else, so if so, please let me know and I’ll take this reply down!

I ran into an issue where sample was aspirated, then an error occurred. Operators proceeded to try to recover but by the time I arrived the method was aborted and about 950uL of sample volume was left in 1mL tips!

Because of the large volume in the tips, trying to aspirate extra volume prior to a dispense step wasn’t an option (plunger doesn’t go that high + liquid would hit the filter in the tips) and from my knowledge, every dispense needs to have an aspiration step proceeding it (correct me if I’m wrong though!). In the end the samples had to be tossed out because I couldn’t think of any way to just dispense the volume that was in the tips.

Has anyone recovered samples from a similar situation?

Thanks!

---

## [Reply #115] Luke Witt (@LukeWitt)
*Posted: 2022-12-16T21:11:18.571Z*

I don’t know if there’s an “official” way to do this, but you can use the screw that manipulates the squeezer motor to manually eject the tips. I’ve put a deep well block under the tip while doing this to catch the tips and sample.

Just make sure you turn the screw back and reinitialize the instrument to make sure everything is still in spec

---

## [Reply #116] Samuel Mohler (@smohler)
*Posted: 2022-12-16T22:55:03.491Z*

Definitely unofficially get out of jail free card. Can attest.

---

## [Reply #117] Landon Sturgeon (@sturgeoj)
*Posted: 2022-12-17T05:52:11.555Z*

Yikes! I never thought about manually turning those screws. Have you had issues with pipetting afterwards? Not sure if the samples I was trying to rescue were precious enough for me to potentially break a channel haha, but thanks for the tip. It’s always good to have at least one way to recover in your back pocket.

---

## [Reply #118] Stefan Golas (@Stefan)
*Posted: 2022-12-17T15:49:55.173Z*

*(empty post)*

---

## [Reply #119] Stefan Golas (@Stefan)
*Posted: 2022-12-17T15:50:27.658Z*

*(empty post)*

---

## [Reply #120] Stefan Golas (@Stefan)
*Posted: 2022-12-17T15:51:08.961Z*

*(empty post)*

---

## [Reply #121] Jason DesRosiers (@JDesRo)
*Posted: 2022-12-19T13:47:09.859Z*

[![IMG_0135](images/314_001_9db55aff100dc1403b6011222b8de010fc16eb6f_2_375x500.jpeg)

IMG\_01351536×2048 158 KB](images/314_001_9db55aff100dc1403b6011222b8de010fc16eb6f_2_375x500.jpeg "IMG_0135")

There isn’t much of a chance that turning these will damage the machine. It is important that it be in the somewhere near the middle of the travel during the next initialization as they can get stuck in a spot where they won’t initialize.

It might also make sense to add a custom error recovery that will initialize the pipettes in the z axis then, once you have something under the tips, will then give you the option to initialize the dosing drives via firmware command. This should allow you to recover the volumes.

From there a re-init of the system will dispose of the empty tips.

Not sure what type of error you are having but if it is frequent enough for this to be a regular thing I recommend getting some service for your unit.

---

## [Reply #122] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-12-19T13:52:22.572Z*

That is a blast from the past! Used that image for many years!

Here’s a [video](https://download.hamiltonsupport.com/wl/?id=Dv8zSl8omAdtnfLSbGhtvaJv2AVSLLC6) demonstrating manual removal of the tip from a channel.

To download all the STAR maintenance videos and a player, see [this link](https://download.hamiltonsupport.com/wl/?id=GylaDyikwZ82FmDg2Vo1bzZSiS6gU8nK).

-Eric

---

## [Reply #123] Jason DesRosiers (@JDesRo)
*Posted: 2022-12-19T15:30:30.695Z*

Just a quick note on those maintenance videos you posted. (Thank you BTW!)

The video for the 96 head o-ring replacement is missing some very important information. There are different torque settings for different channels and head versions so it is advisable to at least consult with a service tech before attempting such a thing.

---

## [Reply #124] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-12-19T15:35:11.887Z*

Good point, Jason. These videos are more for general guidance on basic maintenance tasks. If you do not want a particular section or video to be visible to the end user, then it is possible to edit the HTML code. In the index.html file found in the maintenance videos html folder, comment out an entry to not display the video.

---

## [Reply #125] Martin (@Martin)
*Posted: 2022-12-22T07:06:43.921Z*

Recently, we get this warning message after modifying one of our methods at the start of each run.

![2022-12-21 13_36_36-Sample Preparation for Mass Spectrometry](images/314_001_72e842ad8cb0033ed28048b92149badfeb770d86.png)

Clicking OK lets us continue the run, clicking Help opens the Hamilton Method Editor.  
Do you know this error and what does it mean? What to do to prevent from popping it up?

Thank you a lot  
Martin

---

## [Reply #126] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-12-22T13:41:40.945Z*

Hi Martin,

I have only seen a similar message when there were also syntax errors in the hsl file. What modifications were made prior to receiving the message? Do you have a saved copy of the method prior to making changes and if so, can that be executed without issues?

Please message me directly with copies of the method and trace file so we can help troubleshoot further.

Thank you,

-Eric

---

## [Reply #127] Kalpesh Gupta (@Kalpesh)
*Posted: 2023-01-02T03:25:30.091Z*

Nope there is no chance of breaking any thing. i did that several times. this is the safest way.

---

## [Reply #128] Martin (@Martin)
*Posted: 2023-01-12T12:56:04.125Z*

Eric, I am still about to figure out the root cause for the “block marker error” described above.

In the meantime, I am fighting with a solution for adding a tube (container.ctr) onto a carrier (rack.rck) during runtime. The reason why I want to do this is because upfront it is not known which tube is actually present. It works fine for adding a rack (*.rck) onto a template (*.tml) using the function DevAddLabwareToTemplate of HSLDevLib, but the function DevAddContainerToRack of HSLDevLib returns zero (failure) and I don’t know why. No further explanation is given in the trace file. Hope someone can help me here.

---

## [Reply #129] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-01-12T14:35:31.468Z*

[@Martin](/u/martin) - Without seeing the parameters being fed into the function in your method, it would be very difficult to pinpoint exactly what is causing the function to return false. That function is a native low-level VENUS element function, not explicitly programmed in HSL, which is why there aren’t embedded traces.

Some possible causes:

- Improperly specified labware ID of the rack
- Incompatible position ID for rack labware definition (numeric string vs alphanumeric string; position identifier not defined)
- Variable for position ID of type integer instead of string (in the case of numeric positions)
- Improperly specified definition config file path
- Container definition exceeds the length/width boundaries of the rack, due to excessive diameter or improperly applied offsets

I would trace every parameter leading into the function, including the configuration/definition file of the rack you are attempting to manipulate. If you add those traces in, and can send me the trace file, I would be happy to take a look.

Regarding the block marker error, those are caused by corruptions or manipulations to the VENUS generated method dependency files (.hsl, .sub) when using method editor. We would need a pkg of the method to try to troubleshoot.  
-Nick

---

## [Reply #130] Martin (@Martin)
*Posted: 2023-01-12T15:24:13.283Z*

Dear Nick,

Thank you for your fast response. Based on your suggestions I did some tests and figured out that the error is based on the position ids not being defined for the empty carrier. When using an empty sample carrier (box “Load rack with containers” not checked) the error occurs whereas when I use a carrier with pre-loaded tubes the function AddContainersToRack works fine.  
This means, somewhere in the background the position IDs must be defined to be “1” to “32”, can I do this in the .rck file without pre-loading any (not actually correct) tubes?

Kind regards  
Martin

---

## [Reply #131] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-01-12T15:51:52.924Z*

[@Martin](/u/martin) - My understanding is that the HSLDevLib function you are attempting to use replaces existing containers at a rack position. It is possible that the low level implementation code is checking for the current container definition before replacing it, causing the function to return.

The rack would have position IDs whether or not you enabled container functionality, specified by the number of positions

![image](images/314_001_1d04c7983024acaa7d5958ec9676dc3bae28bf37.png)

And indexing settings

![image](images/314_002_94f167ce68718c021e5cf1f94322be4820f24f3d.png)

Defining a rack devoid of containers eliminates key configuration data in the definition file VENUS uses to interact with the positions/wells of a rack. I suggest using racks populated with a container definition that you may need to use, and replacing at runtime in the instance that the tube/container definition needs to change.

-Nick

---

## [Reply #132] Martin (@Martin)
*Posted: 2023-01-13T05:57:30.696Z*

Thank you, Nick, for your detailed insight which gives me a deeper understanding of how labware definition can be made.  
I will do as suggested and configure the rack to be pre-loaded with dummy containers that will be replaced during runtime.

---

## [Reply #133] Max Gildemeister (@max_gildemeister)
*Posted: 2023-03-02T21:14:07.271Z*

I’m trying to read a set of key value pairs from a csv, and within Venus load these into variables with names equal to the key string and values equal to those in the csv. [@smohler](/u/smohler) thought there might be some kind of HSL Eval() function that could help with this?

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) [@NickHealy\_Hamilton](/u/nickhealy_hamilton)

Thanks!  
Max

---

## [Reply #134] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-03-02T21:34:53.238Z*

[@max\_gildemeister](/u/max_gildemeister) - It is not possible to dynamically update the name/identifier of a variant in VENUS or HSL, only the value the identifier maintains. Variant identifiers must be declared by the programmer.

In your case, it sounds like it would be appropriate to use a dictionary, via the Dictionary library of [HSLExtensions.](https://download.hamiltonsupport.com/wl/?id=NyQVLxtYwC1fZE8cgOzRMgCUlt5DerVH). Dictionaries are purpose built for maintaining key/value pairs, and can be a useful tool for dynamic programming in VENUS. There has already been some general discussion related to dictionaries in VENUS in a couple of threads here, linked below.

<https://forums.pylabrobot.org/t/2d-arrays/852>

<https://forums.pylabrobot.org/t/returning-a-dictionary/939>

-Nick

---

## [Reply #135] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-03-02T21:38:09.655Z*

[@Stefan](/u/stefan) - Given the number of different VENUS topics generated, should we consider retiring this thread?

For programming questions, I am a fan of discrete threads that boost searchability of topics, which are also easier to keep organized. This single thread has likely touched on over a dozen different topics under the umbrella of VENUS.

-Nick

---

## [Reply #136] Samuel Mohler (@smohler)
*Posted: 2023-03-02T21:49:56.243Z*

It has grown quite considerably in topic…

---

## [Reply #137] Me (@luisvillaautomata)
*Posted: 2023-03-02T22:11:15.109Z*

I blame [@smohler](/u/smohler)

---

## [Reply #138] Stefan Golas (@Stefan)
*Posted: 2023-03-02T22:52:19.310Z*

Yeah good idea, Ill lock it soon.

---

## [Reply #139] Stefan Golas (@Stefan)
*Posted: 2023-03-03T02:44:51.246Z*

*(empty post)*

---

## [Reply #140] Rick Wierenga (@rickwierenga)
*Posted: 2023-03-03T21:31:11.999Z*

Please use the VENUS board to create a new thread for each question!  
<https://forums.pylabrobot.org/c/hamilton-venus/7>

---
