# Improved Liquid Class Editor

- **Topic URL:** https://labautomation.io/t/improved-liquid-class-editor/6090
- **Topic ID:** 6090
- **Total Posts:** 10

---

## [Question #1] Jacques Blignaut (@Jacques_Blignaut_01)
*Posted: 2025-05-24T13:18:26.110Z*

Hi Everyone,

This is a repost of something that I initially posted on the internal Hamilton / Hamilton distributor Discourse page. I realize that most people here probably don’t have access to that site and I would like to share a tool that may help improve your day to day liquid handling optimizations if you work on Hamilton’s.

The Liquid Class Editor is one application, in particular, that could benefit from additional functionality. In the spirit of improvement, I have written an Improved Liquid Class Editor from the ground up. It is fully compatible with Venus 4, 5, 6 as well as with the STAR, Nimbus and Vantage / STAR V platforms.

You can find the installer and documentation below. I’d love to hear your feedback or any suggestions for further improvements:

[drive.google.com](https://drive.google.com/file/d/1URr0tiQJ2OaxUS1LgJMDx0entkqk4w8_/view?usp=sharing)

### [setup\_ImprovedLiquidClassEditor.exe](https://drive.google.com/file/d/1URr0tiQJ2OaxUS1LgJMDx0entkqk4w8_/view?usp=sharing)

Google Drive file.

[drive.google.com](https://drive.google.com/file/d/1xS156oa6OIqmPvO0z6pJee92nEtMN8b-/view?usp=drive_link)

### [Improved Liquid Class Editor.pdf](https://drive.google.com/file/d/1xS156oa6OIqmPvO0z6pJee92nEtMN8b-/view?usp=drive_link)

Google Drive file.

Note - This is not an official Hamilton tool, but has been written by a distributor (Separations).

**Improved Liquid Class Editor**

### Summary:

All original features of the official Hamilton liquid class editor are preserved in this application, and both can be used interchangeably. It supports STAR, Nimbus and STARV / VANTAGE.  
An exception is MagPip liquid classes, as none of these channels are available in our region to test.  
In addition, some improvements have been made to make the application more user friendly and modern. It is hoped that these enhancements will increase the user experience and ease the day to day work of liquid handling tasks.  
Note – This is not an official Hamilton product

### Key Improvements:

Search bar:  
It is now possible to search the database using multiple criteria simultaneously:  
![:black_small_square:](https://labautomation.io/images/emoji/twitter/black_small_square.png?v=13 ":black_small_square:") Liquid Class Name  
![:black_small_square:](https://labautomation.io/images/emoji/twitter/black_small_square.png?v=13 ":black_small_square:") Liquid Name  
![:black_small_square:](https://labautomation.io/images/emoji/twitter/black_small_square.png?v=13 ":black_small_square:") Tip Type  
![:black_small_square:](https://labautomation.io/images/emoji/twitter/black_small_square.png?v=13 ":black_small_square:") Dispense Mode  
![:black_small_square:](https://labautomation.io/images/emoji/twitter/black_small_square.png?v=13 ":black_small_square:") Origin

For example, to quickly display all liquid classes based on water with 50 μL non-filtered tips:  

[![image](images/6090_001_cd390b35d4b5001fc707576611f34f0205944006_2_690x147.png)

image1913×410 26.2 KB](images/6090_001_cd390b35d4b5001fc707576611f34f0205944006_2_690x147.png "image")

Similarly, to display only user created liquid classes that contains the characters “TWB”:  

[![image](images/6090_002_cf999631ef0441cd5199b4d4e044a4b92eb05a35_2_690x127.png)

image1920×356 24.7 KB](images/6090_002_cf999631ef0441cd5199b4d4e044a4b92eb05a35_2_690x127.png "image")

The same searching capabilities are available when importing as well as when exporting liquid classes. For example, to only show user-created liquid classes from the import database:  

[![image](images/6090_003_36f648291894ad98c8c81853ed28edac3947fed5_2_690x306.png)

image1920×853 58.8 KB](images/6090_003_36f648291894ad98c8c81853ed28edac3947fed5_2_690x306.png "image")

In a like manner, when exporting, for example, to quickly show only user created liquid classes from a specific client that you want to export:  

[![image](images/6090_004_da1ed50d720b5bb9972eb73004ad800427312bc6_2_690x150.png)

image1090×238 89.8 KB](images/6090_004_da1ed50d720b5bb9972eb73004ad800427312bc6_2_690x150.png "image")

#### Back-up Functionality:

It is possible to back up the entire database at any time via the menu “Tools” → “Back-Up Current Database”:  

[![image](images/6090_005_67c2b18449871c84e081d42a72956a7f065ed6a5_2_690x69.png)

image1090×110 35.7 KB](images/6090_005_67c2b18449871c84e081d42a72956a7f065ed6a5_2_690x69.png "image")

A confirmation message will be displayed showing the path to the back-up folder, with the back-up database named based on the current date and time:  

[![image](images/6090_006_b10f29372feaaf00ca7f1ef05c9dabff4e0f4f35_2_690x245.jpeg)

image799×284 51 KB](images/6090_006_b10f29372feaaf00ca7f1ef05c9dabff4e0f4f35_2_690x245.jpeg "image")

It is also possible to back-up and individual liquid class via the right click context menu and selecting “Back-up Liquid Class”:  

[![image](images/6090_007_35a5b31afa97b241989850dd8bcfc9c7d913d9ae_2_690x181.jpeg)

image1090×286 94 KB](images/6090_007_35a5b31afa97b241989850dd8bcfc9c7d913d9ae_2_690x181.jpeg "image")

Subsequently, a back-up of the liquid class will be created and named according to the current date and time:  

[![image](images/6090_008_9634f80d3c9602e922c5ec0c0ff9b3e7239f6729_2_690x190.jpeg)

image1090×301 93.1 KB](images/6090_008_9634f80d3c9602e922c5ec0c0ff9b3e7239f6729_2_690x190.jpeg "image")

#### Multiple Open Liquid Classes:

It is now possible to have multiple liquid classes open simultaneously in order to aid in comparison, etc. If working with multiple monitors, these can be displayed on different screens.  
When 2 liquid classes are open, the windows will automatically be resized to take up the available screen space, but each window can be dragged and re-sized as necessary:  

[![image](images/6090_009_4003949e61c4b787118ff40b9af17699aca9f8a2_2_690x370.jpeg)

image1038×557 104 KB](images/6090_009_4003949e61c4b787118ff40b9af17699aca9f8a2_2_690x370.jpeg "image")

#### Graphical Representation of Correction Curve:

A graph of the correction curve vs the theoretical volume has been added to facilitate comparison and easy identify large deviations. For example, in Figure 11, below it is easier to identify that the 10 µL corrected volume is far too high to be deemed reasonable.  

[![image](images/6090_010_5a94a7aab9f708d14074ce71b959d3cab39a70b5_2_690x370.png)

image1090×585 54.2 KB](images/6090_010_5a94a7aab9f708d14074ce71b959d3cab39a70b5_2_690x370.png "image")

[![image](images/6090_011_8deee4ff530fb8502321ede04b9a0c1de71168fd_2_690x370.png)

image1090×585 54.7 KB](images/6090_011_8deee4ff530fb8502321ede04b9a0c1de71168fd_2_690x370.png "image")

#### Automatic setting of TADM Tolerance Bands:

It is now possible to automatically set the upper and lower TADM tolerance bands to exactly match the respective guidance curve. This can either be saved as is, or used as a convenient starting point for further adjustments. Via the menu “Guidance Curves” → “Set TADM Bands to match Guidance Curves”:  

[![image](images/6090_012_6bd75b02187a4ef06a161356ec49ca44ccb739bd_2_690x370.png)

image1090×585 104 KB](images/6090_012_6bd75b02187a4ef06a161356ec49ca44ccb739bd_2_690x370.png "image")

[![image](images/6090_013_5759c48eb5ca37748713f43ae796032f0e2e1f51_2_690x372.jpeg)

image1090×588 97.7 KB](images/6090_013_5759c48eb5ca37748713f43ae796032f0e2e1f51_2_690x372.jpeg "image")

Every 10 milliseconds, a point will be added that exactly matches the guidance curve. This can be used as a convenient starting point for further modification. As a TADM band is only allowed in 10 millisecond increments, the graph is completely saturated on x, however additional points can be added, and manipulated provided points are deleted to make space for them.

#### Real Time Guidance Curve Update:

The guidance curve formulae can be adjusted as per the original Hamilton application via the menu “Guidance Curves” à “Guidance Curve Formula”  

[![image](images/6090_014_2fd6dc15f45e181815d090e20193a48dfe3db4b3_2_690x84.png)

image1090×133 35.9 KB](images/6090_014_2fd6dc15f45e181815d090e20193a48dfe3db4b3_2_690x84.png "image")

[![image](images/6090_015_74cf67e7eadc8890fcb8f8c9c82c4278c180a891_2_690x371.jpeg)

image1090×587 121 KB](images/6090_015_74cf67e7eadc8890fcb8f8c9c82c4278c180a891_2_690x371.jpeg "image")

As the guidance curve formula parameters are modified, the curves are automatically updated. This allows ease of visually observing how each parameter effects the curves and ensuring that the curves properly encapsulate the TADM recordings with sufficient space for run-to-run variation.

For example, as the Ccorr parameter is updated from 1.1 to 1.7 the guidance curve is refreshed with every increment. You can set the TADM bands to match these new guidance curves as described above (Guidance Curves” → “Set TADM Bans to match Guidance Curves”)

[![image](images/6090_016_c87b15fa93aa9a3b22ea6d0ebb64938c4f75415f_2_690x374.jpeg)

image1090×592 127 KB](images/6090_016_c87b15fa93aa9a3b22ea6d0ebb64938c4f75415f_2_690x374.jpeg "image")

[![image](images/6090_017_b487b1c1d76c91a927170816cdd8f0d1f1fcc213_2_690x372.jpeg)

image1090×589 103 KB](images/6090_017_b487b1c1d76c91a927170816cdd8f0d1f1fcc213_2_690x372.jpeg "image")

As with liquid classes, it is possible to display multiple TADM curves for different liquid classes side by side, or even the aspirate and dispense steps of the same liquid class. Finally, by dragging the spacer to the far left, the TADM curve can be made to take up the entire screen:

[![image](images/6090_018_95feb40c5ec0e0e413faae07a7f3184743b8c1d1_2_690x369.png)

image1090×584 126 KB](images/6090_018_95feb40c5ec0e0e413faae07a7f3184743b8c1d1_2_690x369.png "image")

### Checksums:

If checksums are disabled under “Security Settings” in the Venus System Configuration Editor, then this and the original Hamilton Liquid Class Editor can be used interchangeably. There is no need to set the checksums before running the associated Venus method.  

[![image](images/6090_019_2ba9994c4d4f1134301fc287b33d1ada232eb83f_2_690x179.png)

image1090×284 29.5 KB](images/6090_019_2ba9994c4d4f1134301fc287b33d1ada232eb83f_2_690x179.png "image")

As this is not an official Hamilton product, the developer does not have access to the checksum algorithm used in the original liquid class editor. However, it is possible to use a Venus method to set the checksums.  
If Checksums are enabled in the System Configuration Editor, and for whatever reason it is necessary or desired that the method runs with this enabled, then the process is as follows:

1. After all liquid class modifications performed with the Improved Liquid Class Editor, Disable Checksum verification in the System Configuration Editor.
2. Via the menu , select “Tools” → “Add Checksums to Current Database” :  

   [![image](images/6090_020_9acd6c5d331fcbded21895af194ebab5e652d245_2_690x70.png)

   image1090×111 37 KB](images/6090_020_9acd6c5d331fcbded21895af194ebab5e652d245_2_690x70.png "image")

The following message will be displayed while Venus runs silently in the background:  

[![image](images/6090_021_e29ac32b74d83c1148e2412e1ff96d70085fe08e_2_690x205.jpeg)

image1090×324 59.3 KB](images/6090_021_e29ac32b74d83c1148e2412e1ff96d70085fe08e_2_690x205.jpeg "image")

Note - this may take some time as Venus is running in the background.  

[![image](images/6090_022_011cc405993ab91d6d34c9d59652806fc23b4475.png)

image464×230 29.5 KB](images/6090_022_011cc405993ab91d6d34c9d59652806fc23b4475.png "image")

3. At this point, Checksums have been set in the database as if it was modified by the original Hamilton application. Checksums can be turned on in the System Configuration Editor and the method run without any issues.
4. Note after making any changes using the improved editor, it is necessary to repeat these steps - but only if running with Checksums enabled.

### Installation:

The application exe and all prerequires are packaged in the installer. It simply needs run and a default directory for the application selected. There is also an option to create a desktop shortcut.  

[![image](images/6090_023_9564c7682faa58894f2d9a7a3d05980827d6c149_2_645x500.png)

image695×538 64.5 KB](images/6090_023_9564c7682faa58894f2d9a7a3d05980827d6c149_2_645x500.png "image")

---

## [Reply #2] max (@max)
*Posted: 2025-05-25T18:39:02.819Z*

that’s really helpful and looks great!

---

## [Reply #3] Martin (@Martin)
*Posted: 2025-05-26T06:26:23.689Z*

it really looks promising and very helpful. However, my companies security settings do not classify the installer as secure, therefore I am not able to install it. Indeed, I am not even able to confirm the downloaded file in order to use it for anything. Any suggestions?

---

## [Reply #5] Jacques Blignaut (@Jacques_Blignaut_01)
*Posted: 2025-05-26T09:04:36.547Z*

Hi Martin,

Are you able to download executables from the internet in general? The link should be accessible from any browser. What about the pdf file, where you able to download that?

I would suggest just downloading the installer on another PC where you have admin rights and transferring it over to the PC of interest.

Alternatively, just incase your access to Google drive is the issue I have uploaded the file to WeTransfer, here is the link:

![](images/6090_001_8f4daeb72acd087c45ff7766006eded09712f3fd.png)[wetransfer.com](https://wetransfer.com/downloads/24f9a96b12dd569da967682be1d3153e20250526085826/b9562e?t_exp=1748509106&t_lsid=c492046c-1541-4914-a1bf-aa4c9fc7fefc&t_network=link&t_rid=ZW1haWx8Njc4ZTZhM2FjYzkyNDUzMjI0YTVjOGI5&t_s=download_link&t_ts=1748249938)

### [setup\_ImprovedLiquidClassEditor.exe](https://wetransfer.com/downloads/24f9a96b12dd569da967682be1d3153e20250526085826/b9562e?t_exp=1748509106&t_lsid=c492046c-1541-4914-a1bf-aa4c9fc7fefc&t_network=link&t_rid=ZW1haWx8Njc4ZTZhM2FjYzkyNDUzMjI0YTVjOGI5&t_s=download_link&t_ts=1748249938)

1 file sent via WeTransfer, the simplest way to send your files around the world

It is only available on the free plan for 3 days, so do let me know if it works for you.

Regards,  
Jacques

---

## [Reply #6] Martin (@Martin)
*Posted: 2025-05-26T11:35:20.685Z*

Hi Jacques,

No, it is the file itself. The pdf is not a problem. Maybe it already helps to upload a zipped file? Otherwise I will try to find another computer and a way to transfer it to the organizational computer. However, I am afraid that the installation will also be blocked…

---

## [Reply #7] Jacques Blignaut (@Jacques_Blignaut_01)
*Posted: 2025-05-26T11:54:52.767Z*

Here is the linked to a zipped installer:

![](images/6090_001_ef8769330da24768d3b58831541ca0f1c72fcd03.png)
[wetransfer.com](https://wetransfer.com/downloads/b9058636940b7bd25e1ea1d015c4bfc920250526115346/af967d?t_exp=1748519627&t_lsid=c492046c-1541-4914-a1bf-aa4c9fc7fefc&t_network=link&t_rid=ZW1haWx8Njc4ZTZhM2FjYzkyNDUzMjI0YTVjOGI5&t_s=download_link&t_ts=1748260427)

### [setup\_ImprovedLiquidClassEditor.zip](https://wetransfer.com/downloads/b9058636940b7bd25e1ea1d015c4bfc920250526115346/af967d?t_exp=1748519627&t_lsid=c492046c-1541-4914-a1bf-aa4c9fc7fefc&t_network=link&t_rid=ZW1haWx8Njc4ZTZhM2FjYzkyNDUzMjI0YTVjOGI5&t_s=download_link&t_ts=1748260427)

1 file sent via WeTransfer, the simplest way to send your files around the world

I hope this helps.

---

## [Reply #8] Jacques Blignaut (@Jacques_Blignaut_01)
*Posted: 2025-07-10T07:53:28.576Z*

**Update**  
Now updated with MagPip liquid class functionality via integration with Hamilton’s HxWhiPipLCTool.

---

## [Reply #9] Evan (@evwolfson)
*Posted: 2025-07-10T16:55:59.393Z*

Running into this error when attempting to open the editor on a fresh install:  

[![image](images/6090_001_ffd368e51d0341dbb07961aae8ffc1e87d0a3e69.png)

image462×277 8.25 KB](images/6090_001_ffd368e51d0341dbb07961aae8ffc1e87d0a3e69.png "image")

I do have admin access on this laptop so I’m not sure if this is a security-related issue or something else. Installer ran without issues, and I modified access for the HAMILTON folder after receiving the error the first time. I also uninstalled, then re-ran installer with admin. Any ideas?

---

## [Reply #10] Jacques Blignaut (@Jacques_Blignaut_01)
*Posted: 2025-07-14T06:44:20.295Z*

Hi evwolfson,

A newer version of the installer is available since Friday. Could you please try that? (Accessed via the same link above). Although, the changes do not relate to your issue others have used it without issues.

The issue you are experiencing has to do with access rights. I would suggest trying the following:

1. Right click and run the exe as admin
2. Disable Windows UAC:  

   [![image](images/6090_001_801ad5ff076b4eedb01ce6eadbdaae55104e1904.png)

   image751×550 13.9 KB](images/6090_001_801ad5ff076b4eedb01ce6eadbdaae55104e1904.png "image")
3. Check that the anti-virus / Windows defender is not blocking the application.

Please let me know if this helps.

Regards,  
Jacques

---

## [Reply #11] Jacques Blignaut (@Jacques_Blignaut_01)
*Posted: 2025-07-17T10:29:05.322Z*

Update:  
• Bug fix - Correct point selected when dragging TADM bands.  
• Updated for cases where for some reason the TADM recordings do not all have the same number of time points, see original application for reference (shorter reading is selected):

[![Shortened_TADM_Curve](images/6090_001_e72e116a2a1a7d7bd1b124e194c1dc22d57c2e57.png)

Shortened\_TADM\_Curve961×1001 13.7 KB](images/6090_001_e72e116a2a1a7d7bd1b124e194c1dc22d57c2e57.png "Shortened_TADM_Curve")

I cannot edit the original post unfortunately, so please find updated link:

[drive.google.com](https://drive.google.com/file/d/1htndaORBAgV-inzO98K0eSmKxMZiWJeg/view?usp=sharing)

### [setup\_ImprovedLiquidClassEditor.exe](https://drive.google.com/file/d/1htndaORBAgV-inzO98K0eSmKxMZiWJeg/view?usp=sharing)

Google Drive file.

---
