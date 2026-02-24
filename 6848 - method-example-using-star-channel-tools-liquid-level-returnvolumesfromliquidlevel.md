# Method Example Using "STAR_CHANNEL_TOOLS::LIQUID_LEVEL_ReturnVolumesFromLiquidLevel"

- **Topic URL:** https://labautomation.io/t/method-example-using-star-channel-tools-liquid-level-returnvolumesfromliquidlevel/6848
- **Topic ID:** 6848
- **Total Posts:** 7

---

## [Question #1] Amanda Emree (@Madclem1)
*Posted: 2025-11-12T19:12:56.556Z*

Does anyone have a method example using the above command from the Star Pipetting Tool Library?  
I currently have this after command after an aspiration step but I am pretty sure that I am missing something. I have Venus 6.

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-11-13T16:22:06.402Z*

Hi [@Madclem1](/u/madclem1) ,

The demo method that imports with the library has an example:  

[![image](images/6848_001_80bfb8a26aab15ddeb556c3a92775dc1e8109081.png)

image950×265 20.8 KB](images/6848_001_80bfb8a26aab15ddeb556c3a92775dc1e8109081.png "image")

[![image](images/6848_002_3427447c644664ced1d06715bd9459cda2011b62.png)

image1113×490 17.8 KB](images/6848_002_3427447c644664ced1d06715bd9459cda2011b62.png "image")

You are probably missing the **Channel Get Last Liquid Level (Single Step)** return value that is used.

**Note:** Make sure you call the **Channel Get Last Liquid Level (Single Step)** after the command that used cLLD that you want to get the results from. The STAR Tools function can be called later using the variable that is generated.

---

## [Reply #3] Amanda Emree (@Madclem1)
*Posted: 2025-11-21T18:24:08.530Z*

Thank you…I have generated and registered information to lookup height values for the labware I want to get volumes from. How do I translate the heights that I get back to heights that can be used by the lookup library?

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-11-21T18:41:30.661Z*

Hi [@Madclem1](/u/madclem1) ,

If you registered the heights and volumes using the VolumeLookupTool library, then you can use the **LIQUID\_LEVEL\_ReturnVolumesFromLiquidLevel** function to get the calculated volumes back.

[![image](images/6848_001_09f3d96911ecdfd32db2cdaf27f1b8bfc8a37fe2.png)

image414×197 4.93 KB](images/6848_001_09f3d96911ecdfd32db2cdaf27f1b8bfc8a37fe2.png "image")

[![image](images/6848_002_8765b172446be2afd287533efb8c75fc996100a1.png)

image860×538 16.8 KB](images/6848_002_8765b172446be2afd287533efb8c75fc996100a1.png "image")

This function will use VENUS’s standard functions to calculate a volume from a height unless it sees the registered lookup table in the container of the labware. If it sees this table, it will calculate/extrapolate the volume from the table.

---

## [Reply #5] Amanda Emree (@Madclem1)
*Posted: 2025-11-21T19:04:35.031Z*

Ha..I thought I would need to continue to use the Volumelookuptool::CalculateVolumefromHeight.  
Thank you again.

---

## [Reply #6] Amanda Emree (@Madclem1)
*Posted: 2025-11-24T15:02:57.183Z*

Hopefully, one final question…  
I want to output these volumes with their source sequence information, is there a way to add to a mapping file or do I need a separate way to export the generated volumes?

---

## [Reply #7] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-11-24T15:30:38.653Z*

Hi [@Madclem1](/u/madclem1) ,

The easiest approach would be to write your own mapping file using the step returns and the array volumes that recovered from STAR Tools, but you could also use **HSLLabwareStateLib::SetLabwareVolume** command to set the calculated volume to the wells (you will need to progress the sequence as you set the volumes).

[![image](images/6848_001_021f4b4b745dbc383ad57c49b2c528c86712a181.png)

image1001×524 59.8 KB](images/6848_001_021f4b4b745dbc383ad57c49b2c528c86712a181.png "image")

  
This sets the volume to the well in sample tracking which would allow you to make a mapping file for that particular sequence.

---
