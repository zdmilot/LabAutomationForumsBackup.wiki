# How to use tipcounting to calculate remaining tips numbers?

- **Topic URL:** https://labautomation.io/t/how-to-use-tipcounting-to-calculate-remaining-tips-numbers/1344
- **Topic ID:** 1344
- **Total Posts:** 9

---

## [Question #1] xin (@chen)
*Posted: 2023-04-06T15:01:06.397Z*

Hi there,  
Could you please show me how to use tipcounting command? I would like to the program display the tip consuming and dynamic changes.  
Thank u so much.

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-04-06T20:29:49.667Z*

[@chen](/u/chen) - See screenshots below for a simple example, but it is pretty straightforward with the HSLTipCounting library that installs with VENUS as a default. This requires the use of a tipcounter, which is a string value typically assigned by the programmer. This provides an identifier/placeholder for a use by a data base to maintain tip sequence positions during and between runs.

There are two main functions that provide the most use:

**Edit:**  
This is the function that provides access to the GUI where tip positions can be lassoed and manipulated. Provide a sequence and a tip counter parameter. If the tip counter value has not bee used before, it will be added to the database and will default to the full deck sequence of tip positions. If the tip counter does exist in the database already, then the function will read in the sequence based on the current tip counter data.

[![image](images/1344_001_710a00434d8fbf99902c3aa593556b5401c72df2_2_517x187.png)

image834×303 16.9 KB](images/1344_001_710a00434d8fbf99902c3aa593556b5401c72df2_2_517x187.png "image")

Based on the tip counter, you will be prompted with the tip positions as they were the last time the database was updated with a ‘Write’ function. The GUI will allow you to select and deselect positions from the relevant sequence. The sequence will then be updated to reflect the positions chosen in the GUI.

[![image](images/1344_002_7a708643557636dbcd3060887b5e7db4003e1e66_2_517x306.png)

image1044×618 98.9 KB](images/1344_002_7a708643557636dbcd3060887b5e7db4003e1e66_2_517x306.png "image")

**Write:**

This is the function that updates the database with the current state of the tip sequence at the time of function call. You will want to use this after manipulations to the tip sequence. If you don’t call this function after changes are made to the state of the sequence of interest, then the edit GUI will not update automatically between runs.

[![image](images/1344_003_dc805b70f98515fe61163717b641ce998cf950a4_2_517x299.png)

image845×489 18.5 KB](images/1344_003_dc805b70f98515fe61163717b641ce998cf950a4_2_517x299.png "image")

FYI - The HSLTipCounting library can be used to modify or maintain sequences of any labware type. It doesn’t require that the sequence labware needs to be defined for tips, its just the most commonly used scenario.

[![image](images/1344_004_c98e368c565aa27b44b884d53fb1c2db79c5a77f.png)

image1035×298 24.4 KB](images/1344_004_c98e368c565aa27b44b884d53fb1c2db79c5a77f.png "image")

-Nick

---

## [Reply #3] xin (@chen)
*Posted: 2023-04-07T01:58:37.084Z*

Thank you so much, Nick. These really help me a lot. And I have programmed with tipcounting just now, yeah ![:melting_face:](https://labautomation.io/images/emoji/twitter/melting_face.png?v=12 ":melting_face:")

---

## [Reply #4] Matt Newsom (@mnewsom)
*Posted: 2023-04-07T14:48:15.044Z*

![](images/1344_001_48.png) NickHealy\_Hamilton:

> FYI - The HSLTipCounting library can be used to modify or maintain sequences of any labware type. It doesn’t require that the sequence labware needs to be defined for tips, its just the most commonly used scenario.

I… uh… wow. I don’t think I’ve ever tried using a non tip sequence with this library. Neat!

---

## [Reply #5] xin (@chen)
*Posted: 2023-04-08T13:32:33.943Z*

What does the sentence mean? The HSLtipcounting also can be used in a non-tip sequence?

---

## [Reply #6] Gareth Price (@Gareth)
*Posted: 2023-04-09T21:12:03.780Z*

You can use it to allow an operator to edit *any* sequence visually, not just the sequences associated with tips.

---

## [Reply #7] Yass (@Yass)
*Posted: 2023-04-13T07:54:41.412Z*

As a side note : In the HSLSeqLib you also have a SeqEdit command that allows you to achieve the same goal. Very handy to ask users for a graphical selection of the samples they want to process.

---

## [Reply #8] hoai nguyen (@chips-a-hoai)
*Posted: 2023-04-14T15:38:51.752Z*

That’s pretty cool. Never though about using it in that way.

---

## [Reply #9] Jason Evans (@J_Evans)
*Posted: 2023-04-16T13:22:08.480Z*

It is my favorite “hack” feature in VENUS for cherry picking and the like.

---
