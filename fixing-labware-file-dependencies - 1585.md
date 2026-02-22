# Fixing labware file dependencies

- **Topic URL:** https://labautomation.io/t/fixing-labware-file-dependencies/1585
- **Topic ID:** 1585
- **Total Posts:** 15

---

## [Question #1] John Hamann (@3uLdispense)
*Posted: 2023-05-26T21:29:54.805Z*

Hello,

I’m sorting through some legacy Venus methods and I’m noticing that some of my layout files are referencing ML\_STAR labware files from a nonstandard location (another previously imported method). What good options are there for reconfiguring layout to fix the file decencies for original Hamilton files?

I’m also seeing that those duplicate Hamilton files are showing up in the Layout editor, what good options are there for filtering those out?

Thanks!

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-05-30T16:21:36.533Z*

Hi [@3uLdispense](/u/3uldispense),

In order to clean up which Labware Definitions are being used on your Deck Layouts, you’ll need to manually change each Labware to the correct directory, see instructions below:

If you are in VENUS 4 or earlier:

1. Copy the Labware ID from the Labware Properties window (accessed by right-clicking on the Labware on the Layout). I’d also suggest taking a screenshot the XYZ coordinates from the Adjust Location window to avoid re-teaching manually taught positions.  
   ![image](images/1585_001_a807ca205181fa11e0e55fe9b0e4192298c0db90.png)

   ![image](images/1585_002_ae78641df9afaa81e68a906d8d32bf8f88269dff.png)
2. Delete the Labware from the Deck Layout
3. Browse to the new Labware Definition you want to use, add to the Deck Layout, then Paste the Labware ID back into Labware Properties. If the Labware was previously snapped-in to a carrier site, then make sure to snap the Labware into the carrier site again before changing any XYZ coordinates in the Adjust Location window.

If you are using VENUS 5:

1. Instead of deleting and re-adding the correct Labware Definition, there is an option to directly change the Labware after selecting it on the Layout:

[![image](images/1585_003_94684a99ca2911681e5b28f337aabff3a0130178_2_690x162.png)

image819×193 27.3 KB](images/1585_003_94684a99ca2911681e5b28f337aabff3a0130178_2_690x162.png "image")

**NOTE: in any version of VENUS, if replacing a carrier (template) Labware Definition, make sure to remove (click and drag off of the carrier) all associated racks from the carrier before deleting or changing it, otherwise the associated racks will be deleted.**

In order to remove the additional Labware Definitions appearing in the Layout Editor selection window:

1. Find the additional copies of Labware Definitions and delete them (for default definitions, these will typically be in any location outside the ‘HAMILTON\Labware’ folder)
2. Open Method Editor, then open the Labware Editor from the icon  
   ![image](images/1585_004_3583473980749039c4fb6654a523cd87d789edc1.png)
3. Go to File > Generate Labware Category Index, and wait for a pop-up which states ‘Index Created Successfully’  
   ![image](images/1585_005_cbc81b9635e965bd24ffa7a93391ab30576bec09.png)  
   ![image](images/1585_006_b5637dacab3408cd50a182e96344a2024dafbd98.png)
4. Close Labware Editor. If a Deck Layout was open while performing the above steps, close and re-open it and the deleted Labware Definitions should no longer be in the selection window.

Let me know if there are any questions.

Thank you,  
Dan

---

## [Reply #3] Evan (@evwolfson)
*Posted: 2023-05-30T16:31:34.032Z*

Just curious, what file path is being referenced? If it’s a “Jeff” folder then I’ve got a story for you.

---

## [Reply #4] bowlineknot (@bowlineknot)
*Posted: 2023-05-30T18:51:10.142Z*

I’m curious now. Story time!

---

## [Reply #5] Evan (@evwolfson)
*Posted: 2023-05-31T16:51:18.396Z*

It’s not a crazy story, but my old company had a very strong relationship with Hamilton that may have had unforeseen consequences. We often sent methods back and forth, and directly to engineers to assist with applications development, I think this is where all the trouble started.

When trying to develop methods for customers, it’s common to try to isolate interaction between different development projects - we did this with subfolders within Hamilton’s Method folder. What we didn’t fully understand at the time was exporting/importing and how it would duplicate libraries and labware within these folders when sending over to customers.

One of our development folders, the “Jeff” folder and eventually the “Jeff2” folder, held a lot of our base methods that became framework for a lot of customer projects. We used it frequently, and it started creeping into customer development folders as a reference for commonly used libraries (sequence, tracing, etc…). It became so prolific, that it became a sort of “virus” in that we started seeing it pop up at customer sites that we had never actually been to. I had personally seen installs at customer sites that had literally never had contact with the company contain this folder.

So if you ever run into a Jeff, Jeff2, or Clemson2 folder… now you know why.

---

## [Reply #6] Stefan Golas (@Stefan)
*Posted: 2023-05-31T17:11:16.560Z*

Hahahahahaha

---

## [Reply #7] Me (@luisvillaautomata)
*Posted: 2023-05-31T17:23:24.694Z*

Hahahaha that’s amazing!

But also I see those code review processes aren’t so thorough ![:eyes:](https://labautomation.io/images/emoji/twitter/eyes.png?v=12 ":eyes:")

---

## [Reply #8] Gareth Price (@Gareth)
*Posted: 2023-05-31T20:24:33.069Z*

Such a good story. To be honest, I think this is why dependency management is an important feature request for Venus 7. Would be great to have a python-like virtualenv with dependency pinning.

---

## [Reply #9] John Hamann (@3uLdispense)
*Posted: 2023-06-01T16:58:52.273Z*

Thanks for the helpful responses, and the great story. Thankfully I’ve avoided the “Jeff” virus, but I’ve got a bunch of method variations that are *contaminated* with extraneous ML\_STAR labware, copies of standard (and non-standard) libraries in weird places, and cursed references to other methods sub-methods.

If you’ve got a method you want to make a bunch of different modifications to, it might be a good option to make method and layout templates. Don’t just *Save a copy*! Take the time to make your methods in a sustainable way that doesn’t drag several years’ worth of strange file dependencies all over your Hamilton directory.

Also watch out for any weird dependencies your sub-method libraries might be hiding.

Thankfully it seems like Hamilton has noticed this issue and put in some tools in later versions of Venus.

---

## [Reply #10] Bradley Bare (@BirdBare)
*Posted: 2023-06-11T03:57:31.370Z*

I want to add a cheater and much faster workaround:

- Find the new labware path
- Convert the layout file to ascii using the Hamilton bin tool
- Open the file in any text editor.
- Find and replace the old path with the new path.
- Disable checksum validation
- Open and save the layout file. If anything is invalid, it will throw errors upon open
- Re-enable checksum verification,

Done!

---

## [Reply #11] Stefan Golas (@Stefan)
*Posted: 2023-06-11T11:13:55.879Z*

Whoa you can convert layout files to ascii?

---

## [Reply #12] Bradley Bare (@BirdBare)
*Posted: 2023-06-11T14:54:50.391Z*

Definitely!

Use HxCfgFilConverter.exe in Hamilton/bin folder to convert. It works for any “binary” hamilton file. You also don’t have to convert back so don’t worry about forgetting. Hamilton software can read the file both ways.

---

## [Reply #13] Stefan Golas (@Stefan)
*Posted: 2023-06-11T15:47:39.064Z*

Thats astoundingly useful

---

## [Reply #14] Isaac G (@isaacguerreiro)
*Posted: 2023-06-12T21:36:56.355Z*

Would it be possible to versioning also layouts files by converting to ascii? Interesting.

---

## [Reply #15] Stefan Golas (@Stefan)
*Posted: 2023-06-13T01:30:47.830Z*

Yes, certainly it’s possible with a plain text format

---
