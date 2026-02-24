# Venus 6 Layout Editor Issues

- **Topic URL:** https://labautomation.io/t/venus-6-layout-editor-issues/6834
- **Topic ID:** 6834
- **Total Posts:** 5

---

## [Question #1] Devin (@djunk)
*Posted: 2025-11-07T20:06:22.134Z*

I’m reaching out regarding an issue we’ve encountered in Venus 6 compared to Venus 4.

In Venus 4, when multiple labware sequences are positioned on the same deck position, we can right-click on the position and use the “Bring to Front” command to make a specific labware visible. Once that labware is brought forward, we can perform actions such as “Adjust Labware Position” to teach it.

However, in Venus 6, following the same steps (right-clicking the position and selecting “Bring to Front”) does not actually bring the selected labware forward. As a result, we’re unable to select the desired labware for operations like “Adjust Labware Position.”

I’ve attached a video demonstrating the behavior in both Venus 4 and Venus 6 using the same deck layout for reference.

We have issues in 2D and 3D view.

Does anyone have a cheeky work around or solution to this? This is preventing us from teaching the deck (“adjust labware position”). This is a serious and annoying issue.

[Venus 6 video](https://drive.google.com/file/d/1p74sSOLDz3dqxoH2nTlz3djvFps_0kXJ/view?usp=sharing)

[Venus 4 video](https://drive.google.com/file/d/1jdQtxG7qGv1GKxnJDNfDMZ9Q8GwIkR6X/view?usp=drive_link)

---

## [Reply #2] Sorro (@Sorro)
*Posted: 2025-11-10T09:46:23.416Z*

To teach different labware on the same carrier site, I simply keep the “Alt” key pressed while left-clicking on the site. This switches through the different labware.  
Does this work for you?

---

## [Reply #3] Patrick (@PatrickM)
*Posted: 2025-11-10T12:36:38.957Z*

This works. Also, just right clicking anywhere in the deck layout and going to “Salect labware” (you can sort the list by placement, labware type and category if it is too long). But yes, “bring to front” is gone.

I also recommend working with different layers to have a more organised deck.

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-11-10T14:34:09.437Z*

Hi all,

This has been addressed in version 6.3.2 though it was missed in the release notes, so we’ll have to update them.

In 3D mode, when you right-click on a labware on a site with multiple labware, there is an option to Select Labware where you can select the one you want to view properties, adjust location, etc.  

[![image](images/6834_001_7109bdc56add026c0b6c67d52c816aa91b44fea4.png)

image467×386 32.5 KB](images/6834_001_7109bdc56add026c0b6c67d52c816aa91b44fea4.png "image")

In 2D mode, you have the option to Bring to Front to select the labware you want.  

[![image](images/6834_002_843204b220ae9d3d5c421da4621833c736fd7f28_2_478x500.png)

image574×600 81.9 KB](images/6834_002_843204b220ae9d3d5c421da4621833c736fd7f28_2_478x500.png "image")

As [@PatrickM](/u/patrickm) pointed out, you can also right-click on the deck layout (not selecting any labware at first) and you will have an option to Select Labware. This would return the entire list of labware though, which is functional, but not as intuitive as going to the site where the labware is located.

Best regards,

Eric

---

## [Reply #5] Devin (@djunk)
*Posted: 2025-11-10T18:26:46.905Z*

Thank you all for your help!

---
