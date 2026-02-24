# Copying sequence arrays to other labwares

- **Topic URL:** https://labautomation.io/t/copying-sequence-arrays-to-other-labwares/1966
- **Topic ID:** 1966
- **Total Posts:** 7

---

## [Question #1] Nat (@Nat)
*Posted: 2023-08-07T15:57:20.903Z*

Hello all,

I was wondering if there is a way to copy an array of sequences to another labware. For context, I have multiple 96-well plates that all of them share the same pattern of sequences and index size. Is there a better way to streamline this process beside manually creating the sequences and arrays for each plate one at a time?

Thank you,

---

## [Reply #2] Hans-Otto (@yunghans)
*Posted: 2023-08-07T16:53:49.357Z*

I think there are some functions in the sequence library, but don’t remember the exact one.  
Just have a read in the help/“What’s this?” section if the sequence library and you will be able to find your answer or at least a workaround.

if your sequence is “straight forward”, meaning not skipping elements/positions you could also just mark all positions on your 96 dwp and use something like a hitlist workaround (via barcode scanning or user input(sample amount) to then reduce the sequence to the appropriate size.

---

## [Reply #3] Evan (@evwolfson)
*Posted: 2023-08-07T19:41:39.333Z*

Seems like a job for sequence library and maybe a few loops in the method. Not sure if there’s a way to change labware definitions to include default sequences, if that’s what you’re referring to.

Along the same line, if the target sequence is (for example) wells 1-56 instead of 1-96, you could loop along a 1-56 target sequence with your plate as the destination and then you’d only have one target sequence as opposed to changing each labware sequence.

---

## [Reply #4] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-08-07T19:59:17.950Z*

Hi [@Nat](/u/nat),

A useful tool you can use here can be found in the ‘Sequence’ library of the HSLExtensions library suite (download [here](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FHSLExtensions.Setup_v1.1.0.zip&mode=grid&download=1)). This installer will place the ‘HSLExtensions’ folder in your ‘HAMILTON\Library’ folder, and contains several libraries. In the ‘Sequence’ library, you’ll find the function ‘ReplaceLabwareIdentifier’, which allows you to input a sequence and its labware ID, and replace the original labware ID with a new one. The new sequence is returned in the [Bind return value to:] parameter.

![image](images/1966_001_ba680388dc4332c75cdcaa80b97a61d4da7e11b1.png)

Thank you,  
Dan

---

## [Reply #5] Nat (@Nat)
*Posted: 2023-08-07T20:37:04.211Z*

Hi [@DanHartman\_Hamilton](/u/danhartman_hamilton)

Thank you so much as that is exactly what I needed! I was able to download the library but, once I added it to my method, these syntax errors popped up. How can I fix this?

[![Screen Shot 2023-08-07 at 4.33.31 PM](images/1966_001_1cb3dbe6e56afcb336370ea605f9b06d2fb7b12a_2_690x205.jpeg)

Screen Shot 2023-08-07 at 4.33.31 PM1414×422 136 KB](images/1966_001_1cb3dbe6e56afcb336370ea605f9b06d2fb7b12a_2_690x205.jpeg "Screen Shot 2023-08-07 at 4.33.31 PM")

---

## [Reply #6] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-08-07T20:54:47.341Z*

Hi [@Nat](/u/nat),

Those errors are due to a prerequisite library not found on your computer, namely the TraceLevel library. You can get that library by running the installer from this [link](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FASW%20Standard%20v16.zip&mode=grid&download=1).

This installer will place the ASWStandard and TraceLevel libraries on your computer. If you continue to run into syntax issues like these, let me know and we can move to a DM to get everything fixed.

Thank you,  
Dan

---

## [Reply #7] Nat (@Nat)
*Posted: 2023-08-08T00:22:47.570Z*

[@DanHartman\_Hamilton](/u/danhartman_hamilton)

Thank you again! The TraceLevel library resolved the error and the ‘ReplaceLabwareIdentifier’ function works wonder!

---
