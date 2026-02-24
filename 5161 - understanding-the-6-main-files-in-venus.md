# Understanding the 6 main files in VENUS

- **Topic URL:** https://labautomation.io/t/understanding-the-6-main-files-in-venus/5161
- **Topic ID:** 5161
- **Total Posts:** 19

---

## [Question #1] Brad  M. (@Brad)
*Posted: 2024-11-26T21:42:53.986Z*

Hi All,

Methods in VENUS generally have 6 main files: .sub, .med, .stp, .hsl, .lay, and .res

Could a Hamilton expert, perhaps [@BrandonBare\_Hamilton](/u/brandonbare_hamilton), explain a bit more about these files, with an emphasis on the following:

What is the use of each of these files  
What is generally contained in each of these files  
When are the files referenced  
Are the finals text or binary  
Any other nifty info for each of the file types.

I am particularly interested in information about the .sub ,.stp, and .res files

We can file this under things that I should know, but don’t.

---

## [Reply #2] zachary.milot (@zachary.milot)
*Posted: 2024-11-26T22:45:56.797Z*

![](images/5161_001_95_2.png) Brad:

> .sub, .med, .stp, .hsl, .lay, and .res

The best way I can describe it is in terms of ordering coffee:

1. .med (method):

This is like the order the customer gives to the barista. It specifies exactly what you want (e.g., a latte with two shots of espresso, oatmilk, no sugar). It’s the detailed instructions for execution.

2. .hsl (Hamilton Standard Language):

This is the recipe for making the coffee. It tells you what type of coffee, the proportions, the process, and how everything comes together to make the drink.

You can edit these more finite instructions by editing the method/changing how you order but sometimes you need to go in and edit the details which is possible. This should always be a direct copy of what is in the method editor (any HSL edits are only in the .hsl file and do not sync back to the .med file)

3. .stp (steps/3D layout):

This represents the blueprint of the workstation where the coffee is made. It’s how all the components (espresso machine, milk frother, syrup bottles, etc.) are set up to allow the barista to follow the order.

4. .lay (layout):

This is like the table or counter arrangement where the coffee will be served or where additional components (saucer, stirrer, napkins) are placed. It describes the presentation environment.

5. .res (resources):

Think of this as the physical tools and ingredients—the coffee beans, milk, sugar, cups, and even the machines themselves. These are the essential elements required to make the drink.

6. .sub (submethod):

This is like the special preparation for specific components, such as frothing milk, grinding beans, or preparing a flavored syrup. These are the individual tasks or subprocesses that feed into the larger method.

Feel free to let me know if there is any clarification [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) or if I got anything wrong but this is how I see the these file types.

---

## [Reply #3] Brad  M. (@Brad)
*Posted: 2024-11-26T23:04:07.071Z*

Thanks Zac, nice anology!

We normally think that most of these critical files are cached and compiled at runtime, however when we look at our trace and the list of the files used, we do not see [methodName].stp listed in our files.

Today, we had an interesting occurrence where VENUS went to reference the .stp file mid-run and could not find it for whatever reason and the method aborted. The .stp was clearly in the right location, we can see it just fine, so we are interested in when this file is used and why it is not listed in the list of files at the end of our .trc logfile.

Any thoughts?

---

## [Reply #4] Huajiang Wei (@Huajiang)
*Posted: 2024-11-27T01:15:31.486Z*

### hsl and method files (.hsl, .sub, .stp and .med)

hsl files (.hsl, .sub) is the code for main function and sub functions, which are text and can be viewed by any text editor, but it will be different from hsl editor. But these file are protected by checksum, you can not edit with other editors.  

[![hsl editor](images/5161_001_9b97feb379ed9a10bf8ff05ffe20e31ba21ccf61_2_690x485.png)

hsl editor1584×1114 96.4 KB](images/5161_001_9b97feb379ed9a10bf8ff05ffe20e31ba21ccf61_2_690x485.png "hsl editor")

  

[![same file in Notepad](images/5161_002_79931e1dc2a63e8047c4e7354826cb51f377d8f4_2_690x383.png)

same file in Notepad1762×980 59.5 KB](images/5161_002_79931e1dc2a63e8047c4e7354826cb51f377d8f4_2_690x383.png "same file in Notepad")

stp file stores the property of hsl files (like readonly) and parameters for each instrument step.

> You can call it hamilton configuration file (HxCfgFile), the files for method (.med, .stp), deck layout (.lay), labware (.tml, .rck and .cnt) and configuration (.config) are in this format. This file is binary, but you can convert it to text by HxCfgFilConverter.exe. This file contains datas of dictionary like structure.

[![stp file and parameters for Initialization step](images/5161_003_1b3596ba1d977d909d792b469fe541b859e32b05_2_613x500.png)

stp file and parameters for Initialization step1236×1008 32.7 KB](images/5161_003_1b3596ba1d977d909d792b469fe541b859e32b05_2_613x500.png "stp file and parameters for Initialization step")

.med file is a hamilton configuration file, it contains the parameter for editing method. I do not think it is necessary for running, only display line number of running.

There is another workflow file (.wrl), which is about the same as .med file and used for store the parameter for editing workflow instead of method.

### deck layout files (.lay and .res)

.lay file is also a hamilton configuration file, it contain all the datas of deck layout.

.res file is text format, you can see its content, and it store the resources defination.

---

## [Reply #5] colin wehrhan (@cwehrhan)
*Posted: 2024-11-28T23:17:35.884Z*

Hi Huajiang,

I was wondering if you knew what the seemingly random numeric values surrounding the steps were? I thought they were registry addresses but unsure!

[![image](images/5161_001_d752edcd545f5997fe41850cf4af4f2e1d1aadca.png)

image1005×291 10.8 KB](images/5161_001_d752edcd545f5997fe41850cf4af4f2e1d1aadca.png "image")

---

## [Reply #6] zachary.milot (@zachary.milot)
*Posted: 2024-11-30T23:50:13.371Z*

[@cwehrhan](/u/cwehrhan) The values surrounding the steps in your Venus script are Activity IDs. They serve as markers to denote which resources are being utilized during a specific function call and allow the scheduler to map this information to a database or scheduler system for tracking and task execution purposes.

Activity IDs connect specific steps in your script to the resources they use. This is particularly useful for ensuring that resources aren’t over-allocated and for enabling parallel task execution where possible. Thisis mostly used in systems running the Venus Scheduler (not included with Venus 5 but comes out of the box with Venus 6.

When using the scheduler, these IDs help define task dependencies, execution order, and resource availability. They ensure that each activity is properly tracked and aligned with system constraints and task durations . This can be best seen in the graphic below showing where these IDs can indicate that the hardware in the ML\_Star Pipetting arm is used and when other tasks cant be run in parallel if that resource is being used:

[![schedulergraphic](images/5161_001_634bf13f965283d180357a0319d60bad0c251ed3.png)

schedulergraphic720×394 30.4 KB](images/5161_001_634bf13f965283d180357a0319d60bad0c251ed3.png "schedulergraphic")

These IDs are not mandatory, and are somewhat difficult to generate manually when writing in raw HSL (Hamilton Script Language). This isnt a huge deal when you’re not leveraging the scheduler, however if you’re writing bespoke HSL code you can get the codes by integrating your code in line with the insert HSL code and use the method editor to organize your code. To edit these in the method editor you can right click a group or a specific line in the editor and click Activity…

![Grouping](images/5161_002_4e2d1078b934f7787468e4aaa5bc4484c453821d.png)

This will bring up the menu to be able to adjust the needed metadata included with this value. this includes but is not limited to the color which will be displayed within the scheduler upon runtime, the resource activity display name and the seconds which these resources will be utilized for.

[![activity](images/5161_003_17e9fdb9134a356f99569c122e02ed76474e4d6c.png)

activity772×314 16.1 KB](images/5161_003_17e9fdb9134a356f99569c122e02ed76474e4d6c.png "activity")

It is always best to color code and I’ve always followed the color guide provided by hamilton below as the display names in the scheduler run control can get cut off easily. The color code is below:

![colors](images/5161_004_1a13ca1ee37237b0b0e973a76576e9f822ac707b.png)

If you don’t already know any lines starting with // (comment lines) are safe to omit without runtime errors, except for one key exception: the checksum comment at the end of the code. If your system is configured to verify checksums, this comment ensures the integrity of the compiled file and must remain in place.

Your initial thought of registry addresses, it’s understandable as they are numerical and may seem arbitrary at first glance. However, their primary role is to streamline scheduling and resource allocation rather than referencing memory or registry locations.

---

## [Reply #7] colin wehrhan (@cwehrhan)
*Posted: 2024-12-02T19:46:42.250Z*

My coworker pointed out to me that the bracketed section is in the registry. What this means, I am not sure!

[![image](images/5161_001_e6d0186489830145cb30d7ab3b90d2dc7dec4e22_2_690x314.png)

image2559×1165 273 KB](images/5161_001_e6d0186489830145cb30d7ab3b90d2dc7dec4e22_2_690x314.png "image")

---

## [Reply #8] Brad  M. (@Brad)
*Posted: 2024-12-03T22:36:51.804Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) can you help educate us?

---

## [Reply #9] Huajiang Wei (@Huajiang)
*Posted: 2024-12-04T03:36:07.720Z*

It is the Type ID of COM object “Hamilton.HxStepAssignExpression”, which is editor of following step (x=1;).

---

## [Reply #10] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-12-04T21:10:28.958Z*

Hi [@Brad](/u/brad),

[@Huajiang](/u/huajiang) 's [posts](https://labautomation.io/t/understanding-the-6-main-files-in-venus/5161/4) pretty much covered it, but in an effort to hit what they pointed out as well as additional information I have consolidated within a single post below:

The 6 main files that make up a method can be broken down by 3 main categories: Execution Files, Layout Files, and Method Editor Files.

**Execution Files** are files used by Run Control to perform the actions that were coded. They are the lowest level of code that can be written within VENUS and are required for Run Control. These files include **hsl** and **sub**. They are ASCII based files that can opened with the **HSL Method Editor** or any text-based program.

**hsl**

- Libraries that are referenced are stored within this file
- All main Method tab steps are stored within this file
- If a device is used (ML\_STAR for example), it is defined within this file using a layout file as reference
- When a method is being written with Method Editor, the steps are shown within the file with commented tags that reference line number and a unique value that is used to sync up all the files that contain the information that was stored

**sub**

- An extension of the **hsl** file but for any logic that has been stored within a submethod tab in the method
- The sub file will be referenced by the **hsl** and its functions are called within the **hsl** file as if they were library calls
- Utilizes the same comment tags as the **hsl** file
- Includes the OnAbort tab from the method editor file as it is considered a submethod as well

**Layout Files** store all the information regarding the deck. References to the ML\_STAR device as well as any other device originating within the layout are also stored here (TrackGripper, EntryExit, etc). These files include **lay** and **res** files. The files are formatted by default as binary but can be configured to be ASCII as well. Anything that requires direct control over a system requires a Layout file that references a device to be controlled (ML\_STAR).

**lay**

- Includes all of the labware information for the deck layout which includes file paths for labware, coordinates, sequences, properties, etc
- The deck layout editor parses/edits this file and displays the information as 3D visualizations of components in space
- the **lay** files are referenced by the **hsl** so that access to the relevant sequence and positions can be interpreted and sent to the Run Control program which turns each ML\_STAR step into a firmware command to be sent to the instrument

**res**

- Stores resource information that was set by the Deck Layout editor
- By default, a ML\_STAR resource is created, but this information is only needed for scheduled methods
- Defaults to ASCII based and can be opened with any text-based editor

**Method Editor Files** are files that are used by the Method Editor as an in between to store every single line of code within the method. These files include the **med** and **stp** files and are by default stored as binary but can also be configured to be ASCII. The method editor will read through every line within the **hsl** file and match the unique key associated with each step to a dictionary style lookup table with the same key within the med file. The result is the line of code that can be seen within the Method Editor.

**med**

- Includes every non device function within the **hsl** and **sub** files that are connected by a unique key value
- Parameters needed to show this line within the method editor are stored here (image of step, properties of the function, etc)
- Any custom dialog within the method will also have the information compiled within this file
- It is the lookup table for the method editor to turn line-based code into visual based code

**stp**

- Includes all the device-based commands within the method with their own unique key that corresponds to when they are used within the **hsl** or **sub** files
- Includes all error handling options and selected settings that were set for the command that was referenced
- Read only property for the **med** file is stored within this file to disable editing of the **med** file within the method editor

All of these files are utilized to read/write a method using the Method Editor. All of these files are also saved with a check sum that will throw an error at run time during analysis if any one of the files were edited outside of the Method Editor. Only **hsl**, **sub**, **lay**, and **res** files are needed for run control to analyze and compile the method.

The **hsl, sub, med,** and **stp** files must all have the same file name and be within the same folder. The **lay** and **res** files also must be within the same folder and share a file name, but does not have to be the same as the method.

**Example:**

**Method Editor**  
![image](images/5161_001_3b8aea4d410081fe32215efd80ffaeefe3fc9c73.png)

**hsl File**  

[![image](images/5161_002_3670f8e30adecb39cb28fd73a1cb746916875264.png)

image784×95 2.18 KB](images/5161_002_3670f8e30adecb39cb28fd73a1cb746916875264.png "image")

**med File**

```
DataDef,HxPars,3,6d371dbe_77f2_427f_a51d45f7aa65f862,
[
"1ReturnValue",
"t_strLabID",
"1FunctionName",
"SeqGetLabwareId",
"3FieldCount",
"1",
"(FunctionPars",
"3-534642658",
"0",
"(-533921770",
"(0",
"3-534642680",
"0",
"3-534642681",
"91",
"3-534642682",
"91",
"1-534642683",
"sequenceObj",
"1-534642685",
"C:\\Program Files (x86)\\Hamilton\\Library\\HSLSeqLib.hsl",
"3-534642642",
"4756",
"1-533921767",
"",
"3-533921768",
"0",
"3-534642677",
"2",
"1-533921769",
"",
")",
")",
"1-533921771",
"",
"1-534642685",
"HSLSeqLib.hsl",
"3-534642677",
"1",
")",
"3ParsCommandVersion",
"2",
"(BlockData",
"(1",
"1-533921782",
"SingleLibFunction.bmp",
"1-533921779",
"t_strLabID = SeqGetLabwareId(ML_STAR.SMP_CAR_24_15x100_A00_0001);",
")",
")",
"1Timestamp",
"2024-12-04 10:06:18",
"(ParamValue",
"1Value.0",
"ML_STAR.SMP_CAR_24_15x100_A00_0001",
")",
"(Variables",
"(-533921792",
"(SeqGetLabwareId",
"(0",
"10",
"FunctionName",
")",
")",
")",
"(-534118398",
"(t_strLabID",
"(0",
"10",
"ReturnValue",
")",
")",
")",
"(-534118399",
"(ML_STAR.SMP_CAR_24_15x100_A00_0001",
"(0",
"10",
"ParamValue",
"11",
"Value.0",
")",
")",
")",
")",
")"
];

DataDef,HxPars,3,2bf60795_6fbf_4115_a570f9b8dc10287d,
[
"1ReturnValue",
"t_strPosID",
"1FunctionName",
"SeqGetPositionId",
"3FieldCount",
"1",
"(FunctionPars",
"3-534642658",
"0",
"(-533921770",
"(0",
"3-534642680",
"0",
"3-534642681",
"90",
"3-534642682",
"90",
"1-534642683",
"sequenceObj",
"1-534642685",
"C:\\Program Files (x86)\\Hamilton\\Library\\HSLSeqLib.hsl",
"3-534642642",
"4676",
"1-533921767",
"",
"3-533921768",
"0",
"3-534642677",
"2",
"1-533921769",
"",
")",
")",
"1-533921771",
"",
"1-534642685",
"HSLSeqLib.hsl",
"3-534642677",
"1",
")",
"3ParsCommandVersion",
"2",
"(BlockData",
"(1",
"1-533921782",
"SingleLibFunction.bmp",
"1-533921779",
"t_strPosID = SeqGetPositionId(ML_STAR.SMP_CAR_24_15x100_A00_0001);",
")",
")",
"1Timestamp",
"2024-12-04 10:06:57",
"(ParamValue",
"1Value.0",
"ML_STAR.SMP_CAR_24_15x100_A00_0001",
")",
"(Variables",
"(-533921792",
"(SeqGetPositionId",
"(0",
"10",
"FunctionName",
")",
")",
")",
"(-534118398",
"(t_strPosID",
"(0",
"10",
"ReturnValue",
")",
")",
")",
"(-534118399",
"(ML_STAR.SMP_CAR_24_15x100_A00_0001",
"(0",
"10",
"ParamValue",
"11",
"Value.0",
")",
")",
")",
")",
")"
];
```

---

## [Reply #11] Oliver Sanderson (@OliverSanderson)
*Posted: 2024-12-04T21:45:46.733Z*

[@BrandonBare\_Hamilton](/u/brandonbare_hamilton) thanks for this! Could you expand on how to configure normally-binary files to be stored as ASCII? Is this a setting that can be permanently enabled for all files, or are you just referring to one-off conversions using the converter tool?

---

## [Reply #12] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-12-04T21:52:15.983Z*

Hi [@OliverSanderson](/u/OliverSanderson) ,

They are one-off conversions using the tool. Upon saving a method, the relevant files will automatically be converted back to binary.

---

## [Reply #13] Yolan Weiler (@weiyolan)
*Posted: 2025-02-26T08:40:17.307Z*

Hi all,

What about .hs\_ files? And I’ve also seen .hsi files. For example in the Alpha Numeric Conversion library. Thanks in advance !

---

## [Reply #14] Nick Healy (@NickHealy_Hamilton)
*Posted: 2025-03-03T16:09:15.238Z*

Hi [@weiyolan](/u/weiyolan)

> I’ve also seen .hsi files

.hsi files are reserved/used only for SMT libraries. There isn’t really anything functionally different between HSL and SMT libraries in terms of end utility to execute code in VENUS, but SMTs allow for GUI/drag and drop scripting within method editor with all of the visual features supported by the editor (as well as use of custom dialogs).

When writing/modifying a SMT library in method editor, each save will autogenerate the corresponding HSL code that actually gets compiled and executed at runtime into the SMT’s .hsi file (also autogenerated by VENUS). The .hsi file will have special metadata autogenerated by VENUS to work in tandem with the SMT file to support visual GUI scripting in method editor. This is the same relationship/functionality of a .med file to it’s autogenerated .hsl file, except that local submethods of a method file will have their autogenerated compilation HSL code stored in the method’s .sub file.

> What about .hs\_ files?

Understanding these files and their purpose requires some requisite knowledge of C-style programming and development environments. If you aren’t actively programming in HSL then the details may not be of keen interest, but I’ll do my best to provide a high-level explanation.

In HSL (and many programming languages), libraries are often compartmentalized into **interfaces** and and **implementations** (classes for C style languages). You would need a software developer to give a detailed overview of all the whys and hows here, but for VENUS the interface provides information about what functions the library maintains, not any of the actual source code that make the function work. The implementation contains the actual source code used at run time during execution.

While programming in VENUS, each time you save and update, a parser runs in the background to ensure that your code is compliant with HSL syntax rules and that all references are intact. At edit time, all that is needed for this is the interface file for included libraries. Interface files will typically be much smaller than their corresponding implementation files containing source codes, so use of interfaces will speed up edit time parsing.

**For HSL libraries, the relationship is established as:**  
.hsl - interface  
.hs\_ - implementation

**For SMT libraries, the relationship is established as:**  
.hs\_ - interface (autogenerated by VENUS from SMT)  
.hsi - implementation (autogenerated by VENUS from SMT)

If you explore default HSL libraries installed with VENUS (specifically their .hsl and .hs\_ files) you will find numerous examples.

Further information on this topic can be found in the HSL help documentation under the HSL library section:

[![image](images/5161_001_6394e7abbacca6e3fec2c25de0db0a36d16d8445_2_470x500.png)

image1321×1404 381 KB](images/5161_001_6394e7abbacca6e3fec2c25de0db0a36d16d8445_2_470x500.png "image")

Hope this is helpful. Thanks.

-Nick

---

## [Reply #15] Yolan Weiler (@weiyolan)
*Posted: 2025-03-14T09:48:05.078Z*

Hi Nick, thank you so much for the elaborate and detailed response. Really appreciate it!!

---

## [Reply #16] Yolan Weiler (@weiyolan)
*Posted: 2025-04-15T08:17:23.000Z*

Hi all, another addition to increase further understanding of the venus file system.

It seems it would be a mistake the conclude that .hsl (and related .hs\_, .hsi, …) are independent from the .met or .smt files in the absolute sense. Let’s integrate Custom Dialogs in the discussion.

When I tried to call a custom dialog in a .hsl file (using its registry value found in another method’s hsl) I got the error that the contents from the related /met or .smt were missing. The information available from the register is not enough for the .hsl to run the custom dialog independently from the method files.

Or is there a way to make it independant, by importing the custom dialogs xml files directly into the hsl ?

Thanks in advance for your insights & enjoy your day !

---

## [Reply #17] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-04-16T17:59:42.718Z*

Hi [@weiyolan](/u/weiyolan),

You are correct in that a corresponding .med/.smt/.wfl file is required alongside a .hsl or similar file in order to use Custom Dialogs. This is due to how the low-level code is written, in which the first step that occurs during a Custom Dialog Init function is check for a .med/.smt/.wfl file that matches the name of the .hsl file. If the file is not found, then the error dialog you saw appears. If the file is found, then the data definition which is passed into the Init command is checked for in said file. If the data definition is not found, then a corresponding error occurs. As such, a direct workaround using the .xaml file as a parameter does not exist.

Thank you,  
Dan

---

## [Reply #18] Ashwin Ojha (@asho)
*Posted: 2025-05-14T19:39:24.003Z*

What’s the purpose of the 2 sql database files that are created along with a log file (trace file) when a method is run?

---

## [Reply #19] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-05-22T16:03:36.196Z*

Hi [@asho](/u/asho),

Those two files (.mdf and .ldf) act as backups for Sample Tracking that occurs during a run. Sample Tracking manages a lot of data (barcodes, volumes, transfers, etc.), which may need to be referred to in the future, so creating backup files helps prevent loss of this data if issues with the SQL Server/Database arise.

To expand on this, the SQL Server that is installed alongside VENUS has a maximum capacity of 10GB, which can get filled up quickly with regular instrument usage. As such, when a run starts, a unique Database is attached to the Server, which stores the Sample Tracking information. When the run ends, those backup files are generated and the unique Database is detached from the Server to open room for future runs. If the backup files were not generated, then the Sample Tracking data would be lost when the Database is detached.

Thank you,  
Dan

---
