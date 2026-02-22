# Making the Mapping File LIMS friendly

- **Topic URL:** https://labautomation.io/t/making-the-mapping-file-lims-friendly/3394
- **Topic ID:** 3394
- **Total Posts:** 16

---

## [Question #1] colin wehrhan (@cwehrhan)
*Posted: 2024-04-09T03:09:45.758Z*

I have been playing with the Generate Mapping File smart step and ran into a limitation, where the volume transferred (Tvolume) is the **total well volume at creation time of the File**, not that individual pipette steps transfer volume:  

[![image](images/3394_001_8f638de8578ffacc10fc06fa06047f67b463a116_2_690x389.jpeg)

image1920×1084 216 KB](images/3394_001_8f638de8578ffacc10fc06fa06047f67b463a116_2_690x389.jpeg "image")

This becomes an issue when you have one dispense step that transfers to the same well all in the same dispense step. Since it is showing the CURRENT VOLUME of the target container at creation of the file the mapping function will distinguish each transfer as unique, but show the final volume of the well! I really want a record of every transfer automatically generated!

This makes it a bit hard to interpret into a LIMS as each row is broken down into a unique transfer but the total volume is not the actual volume transferred for that row.

An example, I transferred 40ul 6 times all into the same well:  

[![image](images/3394_002_73903022474a4d81c83834c96e3d2395201c5cbb_2_690x326.jpeg)

image1762×834 181 KB](images/3394_002_73903022474a4d81c83834c96e3d2395201c5cbb_2_690x326.jpeg "image")

When looking at the mapping file it appears that 240ul was transferred each unique row, but alas this is current volume of the container.  

[![image](images/3394_003_caf3d7aa7178d7fac0ba6b8245176ad9f3501212_2_690x88.png)

image2878×369 37.5 KB](images/3394_003_caf3d7aa7178d7fac0ba6b8245176ad9f3501212_2_690x88.png "image")

When interpreting this into a LIMS it works great when you don’t hit the same output well twice! The minute you do you’ll have to do some reverse lookup to see if that well has already been hit.

It’s almost as if I need to write the mapping file between each channel dispense ![:sweat_smile:](https://labautomation.io/images/emoji/twitter/sweat_smile.png?v=12 ":sweat_smile:")  

[![image](images/3394_004_2d53e8a81d9a8ad1352a4d6e7e89ed270ee3039f_2_690x310.jpeg)

image1915×861 196 KB](images/3394_004_2d53e8a81d9a8ad1352a4d6e7e89ed270ee3039f_2_690x310.jpeg "image")

But this doesn’t seem possible haha. Anyone have any hacks for this? I’d really like to use the mapping file report as it does output files for me! I guess I could rebuilt the tool using step return bind functions but do not want to do that…

---

## [Reply #2] Connor Sharps (@CSharps)
*Posted: 2024-04-09T13:30:28.689Z*

I asked a question similar to this a while back. Maybe this will be of use?

<https://forums.pylabrobot.org/t/mapping-files-is-it-possible-to-display-a-volume-pipetted-rather-than-the-total-volume-in-a-target/1299?u=csharps>

---

## [Reply #3] colin wehrhan (@cwehrhan)
*Posted: 2024-04-09T16:21:03.181Z*

Thanks for the link! Dang, looks like its not possible with the standard mapping file output.

Removing the labware virtually is not possible since all my dispenses occur at the same time into the same well, all in one dispense step.

---

## [Reply #4] Daniel Leach (@Optimize)
*Posted: 2024-04-09T16:27:17.652Z*

I had a similar problem,  
I resorted to re-naming the labware ID’s to a MMDDYYY\_hhmmss approach to compartmentalize the pipetting steps - yielding multiple files per labware with volume specific data for the pipetting step that just took place,

i was considering using the HSL database tracking library to see if the individual records could be accessed - but no progress on this front

---

## [Reply #5] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-04-09T16:36:03.577Z*

Hi [@cwehrhan](/u/cwehrhan) ,

You can use the following library to create a Mapping Report using the step return values from the Aspirate and Dispense Steps.

[Report File Store](https://download.hamiltonsupport.com/wl/?id=ioqYJkbWvQo05ARuH8zAQ7afNqfMdz5Q)

[![image](images/3394_001_93fa01c7543b9c3850ad8a2a602dfe7acdde4faa.png)

image1144×390 35 KB](images/3394_001_93fa01c7543b9c3850ad8a2a602dfe7acdde4faa.png "image")

| Pipetting Step | Channel Used | Asp Rack BC | Asp Container BC | Asp LabID | Asp PosID | Asp Volume | Asp Status | Asp Recovery | Disp Rack BC | Disp Container BC | Disp LabID | Disp PosID | Disp Volume | Disp Status | Disp Recovery |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Pool Sample | 1 | ----- | ----- | Cos\_96\_DW\_1mL\_0001 | A1 | 100.0 | No Error | None | ----- | ----- | Cos\_96\_DW\_1mL\_0001 | A12 | 100.0 | No Error | None |
| Pool Sample | 2 | ----- | ----- | Cos\_96\_DW\_1mL\_0001 | B1 | 100.0 | No Error | None | ----- | ----- | Cos\_96\_DW\_1mL\_0001 | A12 | 100.0 | No Error | None |
| Pool Sample | 3 | ----- | ----- | Cos\_96\_DW\_1mL\_0001 | C1 | 100.0 | No Error | None | ----- | ----- | Cos\_96\_DW\_1mL\_0001 | A12 | 100.0 | No Error | None |
| Pool Sample | 4 | ----- | ----- | Cos\_96\_DW\_1mL\_0001 | D1 | 100.0 | No Error | None | ----- | ----- | Cos\_96\_DW\_1mL\_0001 | A12 | 100.0 | No Error | None |
| Pool Sample | 5 | ----- | ----- | Cos\_96\_DW\_1mL\_0001 | E1 | 100.0 | No Error | None | ----- | ----- | Cos\_96\_DW\_1mL\_0001 | A12 | 100.0 | No Error | None |
| Pool Sample | 6 | ----- | ----- | Cos\_96\_DW\_1mL\_0001 | F1 | 100.0 | No Error | None | ----- | ----- | Cos\_96\_DW\_1mL\_0001 | A12 | 100.0 | No Error | None |
| Pool Sample | 7 | ----- | ----- | Cos\_96\_DW\_1mL\_0001 | G1 | 100.0 | No Error | None | ----- | ----- | Cos\_96\_DW\_1mL\_0001 | A12 | 100.0 | No Error | None |
| Pool Sample | 8 | ----- | ----- | Cos\_96\_DW\_1mL\_0001 | H1 | 100.0 | No Error | None | ----- | ----- | Cos\_96\_DW\_1mL\_0001 | A12 | 100.0 | No Error | None |

---

## [Reply #6] colin wehrhan (@cwehrhan)
*Posted: 2024-04-09T23:11:53.815Z*

Perfect! I was about to rebuild this myself but figured someone must have done it already! Thanks for the library!

I’m guessing this also gives you a full return of errors, where the mapping file error codes reported were quite limited

---

## [Reply #7] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-04-10T13:18:50.916Z*

Hi [@cwehrhan](/u/cwehrhan) ,

Correct it will return the last error and recovery used from each pipetting step. Example: **“Insufficient Liquid Error”** and **“Bottom”** for error and recovery.

---

## [Reply #8] Jeremy (@Hipcatinca)
*Posted: 2025-03-11T19:15:57.786Z*

Hi All, I’ve managed to get this library working in the past but for some reason I keep getting the following error: “Report File Store.smt(2,1) : Cannot update. Database or object is read-only.”

Anybody have a clue why I keep getting this on the instrument and also in sim mode on my workstation?

Thanks!

---

## [Reply #9] Hans-Otto (@yunghans)
*Posted: 2025-05-20T12:48:40.094Z*

Hello [@BrandonBare\_Hamilton](/u/brandonbare_hamilton)  
I am trying to use this Library on tubes.  
The Demo version works Fine, I am using single steps in my method as well and I cant find any differences.  
However, I receive this Error when trying to use the library in my own Method:  
….HSLMlStarStepReturnLib.hsl (422): \_Method::StepReturn::GetNumberOfPositions() The parameter is incorrect. (0x0 - 0x0 - 0x1)

I’ve tried to figure it out by myself, but I can’t get it resolved.

Help is very much appreciated!

---

## [Reply #10] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-05-20T13:16:24.525Z*

Hi [@yunghans](/u/yunghans) ,

Can you send a snapshot with your implementation? Tracing out the aspirate and dispense return values also would help.

Just to confirm, are you binding your return to the third option on the aspirate and dispense?

---

## [Reply #11] Hans-Otto (@yunghans)
*Posted: 2025-05-20T13:24:03.952Z*

Thank you fore the quick reply!

Here is the part of the method (I have checked that this step is executed)  

[![image](images/3394_001_0a2abc3d0db7e87a23ccf6a269347e9921a4b2ad.png)

image693×657 47.8 KB](images/3394_001_0a2abc3d0db7e87a23ccf6a269347e9921a4b2ad.png "image")

Here is the trace (ignore that channel 8 piks up a tip, I just switches over to single steps to use the report file store library, will fix that later):  

[![image](images/3394_002_c8125801c3c34385e550ccbe57b5e1d8a6b95df9.png)

image1894×500 34.9 KB](images/3394_002_c8125801c3c34385e550ccbe57b5e1d8a6b95df9.png "image")

How can I trace out the aspirate and dispence values?

I don’t know what I’m binding the return value to - I have not selected anything special.

I will look over the method again and see if there has been some variable-binding which I was not aware of.  
EDIT: I cannot see any variable binding when using single steps (asp&disp), neither in the example method, nor in mine.

---

## [Reply #12] Hans-Otto (@yunghans)
*Posted: 2025-05-20T13:40:17.530Z*

OMG - I just found the “Bind return values to” button by rightclicking on the asp. and disp. single step.  
The method works !!! ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=13 ":slight_smile:")  
So helpful talking to you!

---

## [Reply #13] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-05-20T13:44:06.540Z*

Hi [@yunghans](/u/yunghans) ,

If you right click on the single step, you will see a **Bind Return values…** option.

[![image](images/3394_001_a463509368f09d23a3f7270ddba1bafba85cba97.png)

image596×443 34.6 KB](images/3394_001_a463509368f09d23a3f7270ddba1bafba85cba97.png "image")

From there, you can bind a variable to one of three return options. The third one contains the step return values that you need for the library to be able to parse the information.

[![image](images/3394_002_1bf7b41a9c506fc71e4b71bc20fe487fb2a96e44.png)

image843×399 47.9 KB](images/3394_002_1bf7b41a9c506fc71e4b71bc20fe487fb2a96e44.png "image")

---

## [Reply #14] Hans-Otto (@yunghans)
*Posted: 2025-05-20T13:47:17.343Z*

THANK YOU ! ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=13 ":slight_smile:")

---

## [Reply #15] tnguyen (@tnguyen)
*Posted: 2025-12-15T20:35:11.586Z*

Hello! The link to the library is no longer available. Can it be reposted?

---

## [Reply #16] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-12-15T20:46:23.125Z*

Hi [@tnguyen](/u/tnguyen) ,

I can’t update the link, but it has been uploaded to the public repository.

[Report File Store Demo](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FReport%20File%20Store%20Demo%20240409.pkg&mode=grid&download=1)

---
