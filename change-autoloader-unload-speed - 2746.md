# Change autoloader unload speed

- **Topic URL:** https://labautomation.io/t/change-autoloader-unload-speed/2746
- **Topic ID:** 2746
- **Total Posts:** 15

---

## [Question #1] bowlineknot (@bowlineknot)
*Posted: 2024-01-11T00:16:32.350Z*

Hi all,

I have a 300mL trough on a carrier with about 150mL water. I am able to change the speed at which the autoloader loads the carrier (slowly) by changing the MlStarBarcodeReadSpeed, but during unload the autoloader goes at default speed (fast!). The water sloshes around in the trough during unload.

Does anyone know how to have the autoloader unload a carrier slowly?

Thanks!

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-01-12T14:52:23.218Z*

This can certainly be done, but I’d like to test it myself before providing a solution to ensure it is streamlined. I can follow up with a solution in the next business day or so.

In the meantime, if the protocol allows for it, you can circumvent the issue by disabling the unload step and loading the carrier(s) on the load tray at the carrier stop hook instead of loading on deck.

I take it this is STAR-line, correct?

Thanks.

-Nick

---

## [Reply #3] L001 (@L001)
*Posted: 2024-01-12T17:26:55.577Z*

(assuming Microlab STARLet Hamilton)

You are using smart or single step functions? Usually single steps has more freedom.

You can try ML\_STAR → Single Steps → Preparation → Unload Carrier (Single Step). If the function is not there, you can enabled it here: Tools > System Configuration Editor → Microlab STARLet → Commands

![image](images/2746_001_8c99d296d64f7f00dcf61be49ece7bb988ceeef5.png)

---

## [Reply #4] bowlineknot (@bowlineknot)
*Posted: 2024-01-12T18:43:18.887Z*

Yes, I am using single steps. I don’t see a way to change the unload speed.

---

## [Reply #5] bowlineknot (@bowlineknot)
*Posted: 2024-01-12T18:43:50.144Z*

Hi Nick,

Yes, its a STAR-line instrument.

---

## [Reply #6] Roooo (@Roooo)
*Posted: 2024-01-15T05:35:36.841Z*

Haven’t tried this with the Unload Carrier command, but you can try firmware command “I0AA” with parameter “yv####”. The default for #### is 2000 so could try something like “yv0500” to slow it down. Then run it again after the unload command with parameter “yv2000” to set it back to default.

---

## [Reply #7] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-01-15T21:47:31.555Z*

Edit:  
Password for the linked folder is Hamilton24

Linked [here](https://download.hamiltonsupport.com/wl/?id=OVuqtlXffTX713gRk5elpZW1DBbU4paw) is a function I wrote to control the unload speed of an unload single step. The usage is straight forward, acting essentially similar to the single step with an additional speed parameter:

[![image](images/2746_001_2394e7429074644d4022fef2c5ecb27706f2db8d_2_690x299.png)

image1013×439 16.8 KB](images/2746_001_2394e7429074644d4022fef2c5ecb27706f2db8d_2_690x299.png "image")

This has been tested on system to confirm performance. If you wish to toggle the error behaviors of the step, then open the function and toggle the embedded ‘Unload’ single step error settings as normal (method editor line 33).

Note that the default speed is 128.1mm/s, so setting all the way down to ~10mm/s will likely appear painfully slow, unless your intention is to play a prank on one of your colleagues.

Hope this helps!

-Nick

---

## [Reply #8] bowlineknot (@bowlineknot)
*Posted: 2024-01-16T23:41:48.767Z*

Sweet, thank you. I’ll give it a whirl.

---

## [Reply #9] ninjasquad31 (@ninjasquad31)
*Posted: 2026-02-09T21:16:59.569Z*

Hi Nick, thank you for sharing this! Quick question, I tried implementing this submethod into my method and it does not seem to work. For the carrier I want this applied to, I do have a parameter on it for MLStarBarcodeReadSpeed where it is set at 250 and it allows for the carrier to pulled in slowly. The unload however still is at normal speed. Applying this library, I tried 50 and 10 and both times it still unloads at the normal speed. Am I missing anything? The carrier is holding 3 600mL troughs so we really do need a slow load/unload on this.

Thanks!

---

## [Reply #10] Matthew Smith (@MatthewSmith_Hamilton)
*Posted: 2026-02-10T16:23:11.597Z*

Hi [@ninjasquad31](/u/ninjasquad31),

Would you happen to have a trace file to take a look at when you utilize this command? I can confirm that this custom unload works on a STAR. If the function fails then there are multiple lines that will trace out the reason it fails as well as possibly raising errors. But if you are not on any instrument of the Hamilton STARline then this will not work.

Matt

---

## [Reply #11] ninjasquad31 (@ninjasquad31)
*Posted: 2026-02-10T21:02:32.713Z*

Do you know what I should be looking for in the trace specifically? This is being run on STAR system on Venus 6. I have a carrier that has 2 300mL Troughs and 3 600mL troughs. I have the 300ml troughs set for horizontal barcode scan and the 600 ones are set for a vertical barcode scan. The carrier is pulled in slow (using I assume the MLStarReadBarcodeSpeed parameter) and does the vertical scan first and then unloads the carrier at normal speed to then do the horizontal with a slow scan. That unload is what I need slowed down and where this submethod was applied but does not seem to work here.

Thanks!

---

## [Reply #12] Matthew Smith (@MatthewSmith_Hamilton)
*Posted: 2026-02-11T15:53:46.808Z*

Hi [@ninjasquad31](/u/ninjasquad31),

The custom unload function has the Unload Carrier function in VENUS built into it. The name of the labware you choose to unload should match the deck layout:  

[![image](images/2746_001_6ffa13efbfd01a724d0c642fb3f5a7684f9426bf_2_690x440.png)

image1263×806 40.3 KB](images/2746_001_6ffa13efbfd01a724d0c642fb3f5a7684f9426bf_2_690x440.png "image")

  
By default the tracelevel of this command is set to debug meaning you will get the most information in your trace file unless you change it to be otherwise. Before it ever unloads the carrier it checks your input parameters - if your specified unload speed is above 160 or below 1 you will get an error. And actually I just noticed a small bug with this function:  

[![image](images/2746_002_ec1d2f93655845288ec834cc603f8b3bf8c38c1f.png)

image560×426 30.9 KB](images/2746_002_ec1d2f93655845288ec834cc603f8b3bf8c38c1f.png "image")

  
These "111"s should be numbers instead of strings. Either way it is all in custom error handling so if this is how you are using the function then you’ll see traced type mismatch errors pointing at the error library.  
If your specified speed is within this range then the next steps happen - your specified speed is converted to a valid parameter for a firmware command. If that firmware command fails then an error is raised that is prefixed with something like “Error while running function” or “Main error while running function”. This would also appear in the trace. But if this succeeds then the next step is to finally unload the carrier.  
If any of the above happens resulting in an error your method won’t abort, but your subsequent load step would have the following pop-up:  

[![image](images/2746_003_d569bc8645ecc2a85b6bcb019d97c3f71767b7b5.png)

image328×152 5.39 KB](images/2746_003_d569bc8645ecc2a85b6bcb019d97c3f71767b7b5.png "image")

  
So if you see this then the custom unload function is not working.

On the other hand, you mentioned you read certain barcodes horizontally and others vertically. Does this mean you have a 1D autoload on your instrument (large red scanner rather than a Cognex camera)? If so, the firmware for the 1D autoload isn’t the same and I doubt this function will work.

Matt

---

## [Reply #13] ninjasquad31 (@ninjasquad31)
*Posted: 2026-02-11T16:03:15.463Z*

Ah okay so that could be the issue. I do have the 1d autoloader and not the cognex. Is there a function that would work with the 1d autoloader instead?

---

## [Reply #14] Matthew Smith (@MatthewSmith_Hamilton)
*Posted: 2026-02-12T15:27:13.640Z*

Hi [@ninjasquad31](/u/ninjasquad31),

Unfortunately this was a limitation of the 1D autoload that was corrected with the 2D autoload. Unlike the 2D autoload, the 1D autoload firmware does not expose speed as a direct parameter for unloading a carrier.

So while you load your carrier twice (once to read horizontal and once to read vertical), is there a way to have your barcodes all be in the same direction so the loading happens once? Or if this is at the beginning of the method, can the user manually unload the carrier after the first read?

Matt

---

## [Reply #15] ninjasquad31 (@ninjasquad31)
*Posted: 2026-02-16T15:51:00.496Z*

Hi Matt, we decided to do a double carrier load to avoid the large troughs being unloaded fast. Scan the 300s first, unload, then scan the 600s in slow. Thanks again for looking into this!

---
