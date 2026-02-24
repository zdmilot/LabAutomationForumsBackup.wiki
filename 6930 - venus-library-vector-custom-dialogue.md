# Venus Library - Vector Custom Dialogue

- **Topic URL:** https://labautomation.io/t/venus-library-vector-custom-dialogue/6930
- **Topic ID:** 6930
- **Total Posts:** 4

---

## [Question #1] Daniel Leach (@Optimize)
*Posted: 2025-11-24T12:27:05.638Z*

I want to expand my user interface to include an option for de-selection of samples at runtime,  
I see from the Help file for Vector Custom Dialogues there is a " WorklistDialogShow" which visually looks well aligned with my needs,

However, I don’t see an example for this method in the provided folders ("C:\Program Files (x86)\HAMILTON\Methods\Library Demo Methods\VectorCustomDialogs")

I wanted to see if this was missing for a reason or something wrong on my installation,

I installed ASW Vector Custom Dialogs V1.1.4.exe

Thanks,  
Daniel

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-11-24T16:45:37.547Z*

Hi [@Optimize](/u/optimize) ,

It appears those examples were missed when the installer was put together.

The Worklist option is great for this example that you mentioned. See below a simple example:

**Code**  

[![image](images/6930_001_d5abd74c056d50ad68cec57c329f22ec18d94231_2_690x280.png)

image1136×461 40.9 KB](images/6930_001_d5abd74c056d50ad68cec57c329f22ec18d94231_2_690x280.png "image")

**Dialog**  

[![image](images/6930_002_172d22d7ca17b823a6b46c3a587a553545c03252.png)

image345×430 24.4 KB](images/6930_002_172d22d7ca17b823a6b46c3a587a553545c03252.png "image")

**Results**  

[![image](images/6930_003_7e173bd0858418df004e2be62991f9e70bf06c06.png)

image532×211 4.4 KB](images/6930_003_7e173bd0858418df004e2be62991f9e70bf06c06.png "image")

There are several functions that are marked as **WorklistDialog** that are specific to these functions.  

[![image](images/6930_004_59f9db363cd709c7c84a4aa4485b32fb2a264d70.png)

image349×163 3.5 KB](images/6930_004_59f9db363cd709c7c84a4aa4485b32fb2a264d70.png "image")

There are also global variables that are also specific to these functions.  

[![image](images/6930_005_65056362d0631ae8c83a681024cdc63ec6a9b8da.png)

image439×128 2.09 KB](images/6930_005_65056362d0631ae8c83a681024cdc63ec6a9b8da.png "image")

You need to specify the columns first using the **SetColumns** function and feeding in an array of column headers. Keep note of the number of items you include, as your **AddRow** arrays need to have the same number of times.

You can specify whether the worklist is editable or not, as well as what the starting status/selection is if you want to pre-make decisions for the user.

If you want to show the user a number, make sure to convert it to a string first, as the library only accepts array of strings for its values.

The ID that you set to each row, needs to be unique and an integer. I typically use the loop counter for the loop I use to make the dialog. The ids that are in the output arrays correspond to this value which allows you to tie that ID back to source data so you can add/remove sequence positions or values down the line.

---

## [Reply #3] Daniel Leach (@Optimize)
*Posted: 2025-11-24T18:39:03.216Z*

thanks for the info,

is it possible to automatically assign “exclude” flag into the UI or is this the design of the UI screen for the user to handle this ??

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-11-24T18:47:56.985Z*

Hi [@Optimize](/u/optimize) ,

That would be set on the **WorklistDialogAddRow** command on what the default would be:

[![image](images/6930_001_fd31c0e321d015bfe19b925eb22cd7e56f072969_2_689x242.png)

image1290×453 54.3 KB](images/6930_001_fd31c0e321d015bfe19b925eb22cd7e56f072969_2_689x242.png "image")

In my example, I used Process, but it could have been set to Exclude so that the user has to select something to be processed.

---
