# Venus 6.2 Hit-Picking Power Steps

- **Topic URL:** https://labautomation.io/t/venus-6-2-hit-picking-power-steps/6700
- **Topic ID:** 6700
- **Total Posts:** 13

---

## [Question #1] day (@day)
*Posted: 2025-10-08T14:35:18.112Z*

I used the hit-picking power step to cherry pick aspirate from scanned sample barcode tubes & assign where to dispense them (assigned wells into plate) on the fly.

However, when I swapped 1D tubes in random positions to demonstrate the cherry picking (show the method can find the tube & still dispense into its designated well), I got an “Out of Reach Positions” error.

I’m familiar with the Out of Reach Positions error, but need to figure out a way to incorporate error handling for this since this error happened only for a 1 plate demo & it’s intended to be able to aspirate from wherever the tubes maybe in the carrier into it’s designated wells for multiple plates.

Is there any way to preemptively have it rearrange the channel pattern depending on where the tubes/wells are located (since it already maps where they are from scanning before pipetting)? Or any error handling at all for this?

Any help would be greatly appreciated, thank you to any robotic geniuses who can help!

---

## [Reply #2] day (@day)
*Posted: 2025-10-09T13:57:50.061Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) … Do you guys happen to know of a library that could possibly help with this or any advice?

I figured if anyone knows anything, it’d be you guys. Let me know when you get a chance, thanks again either way.

---

## [Reply #3] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-10-09T14:30:50.003Z*

Hi [@day](/u/day) ,

Power Steps will not compensate for reach for the channels as you are noticing. You would have to use *STAR Channel Tools* to sort the transfer to compensate. With VENUS 6, there is a *LoadAndMatch* funcion that uses the same worklist GUI as the Cherry Pick function but will perform the load step and will match your barcodes and build the sequence for you. You can feed this into the *CHAN\_ACCESS\_Sort* function of your choice to make sure the channels stay within their reach. See below a quick example:

[![image](images/6700_001_5ac55617528aa65c8ac59d76871e44c3c743d6f2.png)

image903×601 59 KB](images/6700_001_5ac55617528aa65c8ac59d76871e44c3c743d6f2.png "image")

Can you confirm your configuration? Are you STAR or Vantage and do you have > 8 channels or a combination of different channels on your gantry?

---

## [Reply #4] day (@day)
*Posted: 2025-10-09T14:50:29.220Z*

I knew I could count on your brilliance, thank you for your quick help [@BrandonBare\_Hamilton](/u/brandonbare_hamilton)

We have it for the STAR, 14 channels. You are the greatest, thank you!

---

## [Reply #5] day (@day)
*Posted: 2025-11-07T14:34:12.959Z*

[@BrandonBare\_Hamilton](/u/brandonbare_hamilton) .. Do you guys happen to have a demo method or anything with the LoadandMatch function?

It runs as if everything is good for this step but then nothing happens & I believe it’s because my LoadMatch\_result returns false. We cannot for the life of us figure out why (we’re applying the same things from the import worklist of the hit picking power step to the loadandmatch/import worklist function step).

Hopefully you can rescue us yet again, already more than grateful for your help! Hopefully last desperate call.

---

## [Reply #6] day (@day)
*Posted: 2025-11-07T14:40:53.851Z*

I also realized, the sequence returns have no positions either. Below is a trace file from a demo version of the method, in hopes this helps solve where we’re going wrong.

2025-11-06 17:14:19.249 Data Handling Steps : Import Worklist - start;

2025-11-06 17:14:19.751 Data Handling Steps : Import Worklist - complete;

2025-11-06 17:14:19.861 USER : Trace - complete; GetLabwareAndPosition(ML\_STAR\Carrier1\Thermo\_48\_Tube\_Honeycomb\_Rack\_0001\B1)

2025-11-06 17:14:19.861 USER : Trace - complete; >> Thermo\_48\_Tube\_Honeycomb\_Rack\_0001, B1

2025-11-06 17:14:19.877 USER : Trace - complete; GetLabwareAndPosition(ML\_STAR\Carrier1\Thermo\_48\_Tube\_Honeycomb\_Rack\_0001\D2)

2025-11-06 17:14:19.877 USER : Trace - complete; >> Thermo\_48\_Tube\_Honeycomb\_Rack\_0001, D2

2025-11-06 17:14:19.908 USER : Trace - complete; GetLabwareAndPosition(ML\_STAR\Carrier1\Thermo\_48\_Tube\_Honeycomb\_Rack\_0001\H3)

2025-11-06 17:14:19.908 USER : Trace - complete; >> Thermo\_48\_Tube\_Honeycomb\_Rack\_0001, H3

2025-11-06 17:14:19.940 USER : Trace - complete; GetLabwareAndPosition(ML\_STAR\PlateCarrier1\Plate2)

2025-11-06 17:14:19.940 USER : Trace - complete; >> PlateCarrier1, Plate2

2025-11-06 17:14:19.940 USER : Trace - complete; Power Step Load and Match - complete

2025-11-06 17:14:19.940 USER : Trace - complete; MATCH? 0

2025-11-06 17:14:19.940 USER : Trace - complete; Trace sequence LoadMatch\_Sources\_Seq\_match - total positions: 0, current position: 0, end position: 0

2025-11-06 17:14:19.940 USER : Trace - complete; Trace sequence LoadMatch\_Destinations\_Seq\_match - total positions: 0, current position: 0, end position: 0

We have a worklist that has the tube barcodes (2D 2 mL tubes in 48 format), we want to find on deck via barcodes & the worklist also has the well positions, we match the plate barcodes & select the target/source sequences (tubes to plates).

I do realize (unlike what we had for the hitpicking), there’s nowhere to tell it what wells to go into. Maybe that’s where the issue is or is definitely an issue in itself.

---

## [Reply #7] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-11-07T15:52:58.435Z*

Hi [@day](/u/day) ,

For the load and match to work without scanning (not using the Autoload) I believe you need to set the barcode of either the plate or the containers before calling the function. If you can upload an example worklist, I can confirm this.

---

## [Reply #8] day (@day)
*Posted: 2025-11-07T16:00:08.727Z*

Thanks for your quick reply, we are beyond desperate as mentioned so cannot thank you enough already. I uploaded a snip of a dummy worklist (this is just an example of 2 vials pooled into 1 well, P1 is the labware name for plate 1 and Rack1 is the labware name for the tube rack).

We have it so the carriers & barcodes are loaded/set prior to the load and match, so we just use the match part for load & match.

I’m not sure how to use this to tell the method what wells to dispense into like the hitpicking method & either way cannot get it to match.

I attacked the load and match step where I choose the column name for the source that has the tube barcodes that are scanned in beforehand. The plate barcodes are scanned & added into an array that’s used for the destination. Then I selected the tube apiration sequence and dispense plate sequence, it seems to find the tube rack and well positions according to the tube barcodes but then returns 0 positions for the sequences & false for match result.

[![image](images/6700_001_a05bce62829c184727aba08a15959eb8bdb0fc9c_2_690x54.png)

image1912×150 9.76 KB](images/6700_001_a05bce62829c184727aba08a15959eb8bdb0fc9c_2_690x54.png "image")

[![image](images/6700_002_0cd72b71d8798252472f3f55ce6d120cbb54798c.png)

image400×150 3.54 KB](images/6700_002_0cd72b71d8798252472f3f55ce6d120cbb54798c.png "image")

---

## [Reply #9] day (@day)
*Posted: 2025-11-07T16:01:44.482Z*

the hit picking is ideal, but then I assume (& don’t see how) we can then use the STAR tools to ensure there is not channel reach error unfortunately (as there is no way it seems to loop the hit picking step with star tools like in your example to calculate the ch. pattern)

---

## [Reply #10] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-11-07T16:40:12.900Z*

Hi [@day](/u/day) ,

Do you have a 2D barcode scanner on the deck? Assuming Rack1 is either the LabwareID or the barcode of the plate, you can set the labware to aspirate from, but the sample barcode needs to be either associated with a well or you need to add a well column for the source. If you have a 2D barcode scanner, then you have the means to attach a barcode to a well after scanning.

---

## [Reply #11] day (@day)
*Posted: 2025-11-07T16:52:17.512Z*

Rack1 is just the labwareID (renamed labware in .lay), same with P1 P1 is labwareID of 1st plate. I have a well column in the worklist (not sure if you saw my attachments?)

Yeah we have a 2D barcode scanner (easyCode) on the deck to scan the 2mL tubes (48 format rack).

I get an array of my tube barcodes from scanning, same with the plates. Tube barcodes are also in SubjectBC column of worklist. I dont understand how to attach a barcode to a well? The tube barcodes is how it’s matched onto the deck, same with the plates, but how do I set the tubes to plate wells via barcodes without overlapping the tube positions set from the barcodes? Do you have an example? Sorry, I feel like I get what you mean, but also am not certain so I dont understand.

---

## [Reply #12] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-11-07T17:15:19.457Z*

When you scan the barcodes on the easyCode, you should get an array of wells, and an array of barcodes that were scanned. After you transport the labware back to its carrier, you need to loop over the arrays and set the barcodes using the **Data Handling Steps : Set Labware Barcode** command. You can hard code the labware ID to match the tube rack and set the barcode and well from the 2D scan results.

[![image](images/6700_001_4693f2939727e9c71e2fed3620bf5b6ec0cb1148.png)

image374×463 7.98 KB](images/6700_001_4693f2939727e9c71e2fed3620bf5b6ec0cb1148.png "image")

In this example I was using the file to set it, but **file1\_Well** and **file1\_ParentBC** could be swapped with the array variables from your barcode scan.

For the Deep Well plate, you can read right from the file and get the well and barcode to set:  

[![image](images/6700_002_fa36cb03021141984e5fe05d0b0d6ec34f0b1aaa.png)

image510×361 23.5 KB](images/6700_002_fa36cb03021141984e5fe05d0b0d6ec34f0b1aaa.png "image")

As long as all barcodes are set to labware ahead of the scan, the Load and Match will return the sequence positions that were found.

[![image](images/6700_003_903ca8ef57a03cddbac2c3d3520cc5bc08ba48e9_2_690x363.png)

image1338×704 25.4 KB](images/6700_003_903ca8ef57a03cddbac2c3d3520cc5bc08ba48e9_2_690x363.png "image")

[![image](images/6700_004_7148d449a918413077929a5ab248fc5875b64118_2_690x249.png)

image1350×489 16.6 KB](images/6700_004_7148d449a918413077929a5ab248fc5875b64118_2_690x249.png "image")

[![image](images/6700_005_8aec6b92e59eed39a2e72c7f8e309468ba51af2f_2_690x299.png)

image1337×581 20.2 KB](images/6700_005_8aec6b92e59eed39a2e72c7f8e309468ba51af2f_2_690x299.png "image")

[![image](images/6700_006_4464ea477c0eb9f135ad8762560781e9d1e69a17_2_690x323.png)

image1286×603 68.3 KB](images/6700_006_4464ea477c0eb9f135ad8762560781e9d1e69a17_2_690x323.png "image")

```
2025-11-07 12:14:18.022 TRACELEVEL : TraceSequence - start;    ----------------------------------------------------------
2025-11-07 12:14:18.023 TRACELEVEL : TraceSequence - progress; Name:    LoadMatch_Sources_Seq_match
2025-11-07 12:14:18.023 TRACELEVEL : TraceSequence - progress; Current: 0
2025-11-07 12:14:18.023 TRACELEVEL : TraceSequence - progress; Count:   3
2025-11-07 12:14:18.023 TRACELEVEL : TraceSequence - progress; Total:   3
2025-11-07 12:14:18.023 TRACELEVEL : TraceSequence - progress; Max:     3
2025-11-07 12:14:18.023 TRACELEVEL : TraceSequence - progress; Used:    0
2025-11-07 12:14:18.023 TRACELEVEL : TraceSequence - progress; LabwareID: AltemisLab_48TubeRack_2mL_0001, PositionID : D1
2025-11-07 12:14:18.023 TRACELEVEL : TraceSequence - progress; LabwareID: AltemisLab_48TubeRack_2mL_0001, PositionID : C3
2025-11-07 12:14:18.024 TRACELEVEL : TraceSequence - progress; LabwareID: AltemisLab_48TubeRack_2mL_0001, PositionID : F4
2025-11-07 12:14:18.024 TRACELEVEL : TraceSequence - complete; ----------------------------------------------------------
2025-11-07 12:14:18.026 TRACELEVEL : TraceSequence - start;    ----------------------------------------------
2025-11-07 12:14:18.026 TRACELEVEL : TraceSequence - progress; Name:    LoadMatch_Destinations_Seq_match
2025-11-07 12:14:18.026 TRACELEVEL : TraceSequence - progress; Current: 0
2025-11-07 12:14:18.027 TRACELEVEL : TraceSequence - progress; Count:   3
2025-11-07 12:14:18.028 TRACELEVEL : TraceSequence - progress; Total:   3
2025-11-07 12:14:18.028 TRACELEVEL : TraceSequence - progress; Max:     3
2025-11-07 12:14:18.028 TRACELEVEL : TraceSequence - progress; Used:    0
2025-11-07 12:14:18.028 TRACELEVEL : TraceSequence - progress; LabwareID: Cos_96_DW_1mL_0001, PositionID : A1
2025-11-07 12:14:18.028 TRACELEVEL : TraceSequence - progress; LabwareID: Cos_96_DW_1mL_0001, PositionID : A1
2025-11-07 12:14:18.028 TRACELEVEL : TraceSequence - progress; LabwareID: Cos_96_DW_1mL_0001, PositionID : A1
2025-11-07 12:14:18.029 TRACELEVEL : TraceSequence - complete; ----------------------------------------------
```

---

## [Reply #13] day (@day)
*Posted: 2025-11-10T15:07:33.538Z*

Apologies [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) for disappearing. I was able to follow what you amazingly provided (you are seriously a hero).. but I ran into a snag, it wasn’t entering the loop to aspirate/dispense, then I ran out of time.

I finally got back to it & got it to work. Oddly, I had to reset the sequences (Load source & destination from the LoadandMatch) before entering the loop & that’s what made it work perfectly. Hoping that sounds normal as I realize it’s different than what you had.

Despite if that should happen or not (hoping it’s good ha)…

**THANK YOU SO SO SO VERY MUCH**!! [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) … you truly save myself/us from so much hardship & are incredibly helpful/informative + teach a lot, etc. There are no words, if there is any way to post a review or write to your team (whatever can pay it forward), please feel free to let me know & I’ll be happy to do so!

---
