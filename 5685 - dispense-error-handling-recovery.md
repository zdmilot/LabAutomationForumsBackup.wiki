# Dispense error handling/recovery

- **Topic URL:** https://labautomation.io/t/dispense-error-handling-recovery/5685
- **Topic ID:** 5685
- **Total Posts:** 5

---

## [Question #1] Galen Miller (@galen.w.miller)
*Posted: 2025-03-07T22:09:48.124Z*

Hello All,

I have a method that watches for clots on the aspiration and records them for the user to manually transfer as needed. The aspiration side works well, but when the sample goes to dispense it throws an error about not having enough liquid (this is also expected). The problem occurs when we push the “Available” button. Instead of going into the well of the DWP to dispense (the default dispense height for samples that don’t error is 10 mm from the bottom) the tip will hover over the top of the well and dispense. This results in bubbles and possible cross-contamination across the plate.

I would like to transfer whatever volume was aspirated, but into the bottom of the well. Does anyone know of a fix for this issue?

Thanks in advance,  
Galen

---

## [Reply #2] Galen Miller (@galen.w.miller)
*Posted: 2025-03-07T22:10:45.399Z*

[![20250226_ERROR](images/5685_001_adc845e44a1a6b54a8465bd2eff0c20ad4b0e56d.png)

20250226\_ERROR585×446 11 KB](images/5685_001_adc845e44a1a6b54a8465bd2eff0c20ad4b0e56d.png "20250226_ERROR")

  
Error for reference. The text reads:  
“Not enough liquid;  
Available are '300.0’ul required are '300.0’ul.”

---

## [Reply #3] Dominik Buchner (@dominik.b)
*Posted: 2025-03-09T18:29:36.595Z*

I believe you could change the dispense mode to empty tips, then everything that is available will be dispensed.

---

## [Reply #4] Galen Miller (@galen.w.miller)
*Posted: 2025-03-10T19:26:27.770Z*

Thanks Dominik!  
That should work for the actual pipetting (which is the most important part). Can you think of any way to still note the wells as errors/failures and pipet to the bottom as a part of the error handling?

---

## [Reply #5] Nick Healy (@NickHealy_Hamilton)
*Posted: 2025-03-10T19:48:11.987Z*

Hi [@galen.w.miller](/u/galen.w.miller)

To track, handle and specify custom actions for specific channels/wells that were affected in a particular ML\_STAR step, you will want to use a combination of **custom error handling by user** and the **step return data** returned from your aspiration step in question.

There are a couple thorough examples already on the forum that I strongly suggest reviewing, as this will guide you to be able to get exactly the level of control you are looking for for this type of scenario:

![](images/5685_001_48.png)
[Increase Channel Height during cLLD error](https://labautomation.io/t/increase-channel-height-during-clld-error/2979/5) [Hamilton (Venus)](/c/hamilton-venus/7)

> Hi [@ninjasquad31](/u/ninjasquad31) and welcome to the forum!
> Custom error handling will be required to overcome this issue but as [@bowlineknot](/u/bowlineknot) mentioned, you can parse the return data from the aspiration step to set additional recoveries custom to the needs of each channel based on whether or not it encountered an error.
> Brief step data overview:
> Step return data can be used or a number of different ML\_STAR steps and capture a ton of useful tracking data for each sample/channel combination of an aspiration ste…

![](images/5685_002_1090_2.png)
[Handling Clot Errors](https://labautomation.io/t/handling-clot-errors/2444/8) [Hamilton (Venus)](/c/hamilton-venus/7)

> Hi [@Kees](/u/kees) ,
> Using the same logic from the example method above, you can do some of these custom error handlings based on the error codes returned. See below a list of the Main Error codes that the logic would use:
> [[image]](images/5685_003_e42dfe0cdf424ae3e72fa189a3649dcded71f2b0.png "image")
> For the submerge depth change, you would need to feed it into your aspiration step as an array of variables, so I would recommend setting the default values outside of the retry loop.
> [[image]](images/5685_004_a11af26a4fa7887f8ba9e73d6d36225b56309990.png "image")
> [[image]](images/5685_005_c479a53d69ae69db7d21d43d7abe303ba3a1bcc5.png "image")
> Within the logic that sets the recovery based on error code, you can a…

In your case, the end goal would be to:

1. Auto ‘Cancel’ channels which throw the error code of interest
2. In an error handler, parse the step data of each channel to determine which (if any) channels were affected
3. For parsed channels, generate a channel pattern and custom sequence corresponding only to the affected channels and wells respectively
4. Use the custom sequence and channel pattern to use an additional aspirate step in the error handler, but this time using ‘bottom’ and ‘available’ step parameters

The linked posts break down this very useful technique in granular detail, highlighting two different use cases.

Hope this helps. Thanks.

-Nick

---
