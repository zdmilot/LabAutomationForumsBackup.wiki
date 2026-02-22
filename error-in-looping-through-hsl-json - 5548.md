# Error in looping through HSL JSON

- **Topic URL:** https://labautomation.io/t/error-in-looping-through-hsl-json/5548
- **Topic ID:** 5548
- **Total Posts:** 5

---

## [Question #1] Kyle (@KAVIV)
*Posted: 2025-02-12T22:39:42.194Z*

Hi all,  
I am using HSLJson library to parse a JSON returned from an API call.  
My method works when called in singleton, but when I loop over it, it always fails on the 8th iteration (regardless of the number of vials. ie 9 or 10 or 11 vials).  
When it fails, the entire Vantage method stops without error handling or cleaning up. The run history status still says ‘running’ but the run control window says ‘completed’. I often need to restart the Vantage to get everything  
online again.

I’ve traced out all steps in the procedure below and it reliably stops on the same HSLJson (line 686, GetStringProperty of HSLJson). But this same code works the 7 times before it!

Apologies in advance for the length, but since the looping causes the error, I’d like to include the entire loop:

Part 1  

[![Snip1](images/5548_001_eece1f690e88f2f1efab99be50fa41f216cd8fb2.png)

Snip1764×656 51.4 KB](images/5548_001_eece1f690e88f2f1efab99be50fa41f216cd8fb2.png "Snip1")

  
Initialize HSLHttp object. Bring the array with the number of barcodes (tubes) in from main method. Begin the loop over each barcode.

Part 2  

[![Snip2](images/5548_002_aec176dcd8c2169133cd6a7119dc223d5ad2f2cf.png)

Snip2784×675 49.8 KB](images/5548_002_aec176dcd8c2169133cd6a7119dc223d5ad2f2cf.png "Snip2")

  
Send the request to ELN to get the UUID of the container from Barcode. This loops twice if it does not go through. The UUID is required for editing container details.

Part 3 (where the method stops on the 8th iteration)  

[![Snip3](images/5548_003_bcd346d15381f47006475066afa5ec610c59cdb4.png)

Snip3774×544 45.3 KB](images/5548_003_bcd346d15381f47006475066afa5ec610c59cdb4.png "Snip3")

  
Line 677: A new HSLJson object is created  
Line 679: JSON response from HSLHttp is parsed into HSLJson object  
Line 681: JSON array element is saved to same HSLJson object  
Line 683: JSON property is retrieved from array element above  
Line 686: “id” value is saved to a string. THIS IS WHERE IT CRASHES (only after 7 successes).  
Line 688: JSON object is released each iteration.

Part 4  

[![Snip4](images/5548_004_197f41d95e29f2f677ca2cdc6cf0d0b98979d6db_2_464x500.png)

Snip4773×832 70 KB](images/5548_004_197f41d95e29f2f677ca2cdc6cf0d0b98979d6db_2_464x500.png "Snip4")

  
Error handling and sending a PATCH to shell.  
These seem to work fine, but I included them incase I need to be closing the shell or file in a different way that might impact memory…

Part 5  

[![Snip5](images/5548_005_34eba1624ea3c6f7ad56ca82eaed316d3040758d.png)

Snip5772×691 56 KB](images/5548_005_34eba1624ea3c6f7ad56ca82eaed316d3040758d.png "Snip5")

  
The second PATCH to shell. Same as Part 4 but under a different end point. Seems to work fine but I’m unfamiliar with best memory handling practices.

Any glaring errors? To me it feels like a memory leak because of the way it just exits, this is supported by the loop compiling the leak. I released the JSON and HTTP (thats not shown in my code but I did and tested after reading the post) so I cant see any other place that a leak could be happening. Are they not releasing?

Is there a way I can trace the object contents or view them?

Thank you all for all your incredible support!!!  
Kyle

---

## [Reply #2] Matt Newsom (@mnewsom)
*Posted: 2025-02-13T14:15:10.998Z*

If you watch the task manager do you see an increased memory usage by run control as it’s going through the loop?

Edit:

There should be a set trace level function in the HSL JSON library. Do you have that set to debug? IDK if this will give you any additional information though.  

[![image](images/5548_001_017a083959886f5cecac7795d96c8c4e5e1bd00a.png)

image866×320 8.6 KB](images/5548_001_017a083959886f5cecac7795d96c8c4e5e1bd00a.png "image")

---

## [Reply #3] Kyle (@KAVIV)
*Posted: 2025-02-13T18:31:50.824Z*

Thank you!  
I turned traces on for both HTTP and JSON libs but it just confirmed that it does start the GetStringProperty but it does not finish it.

Below is a snip from a successful JSON parse:  

[![image](images/5548_001_df0d7a5de5c9dd1f455b71a45b43dc486c8b5097.png)

image1292×748 64.9 KB](images/5548_001_df0d7a5de5c9dd1f455b71a45b43dc486c8b5097.png "image")

The 7 in yellow is the loop number. The first 7 JSON parsing are always successful.  
The blue is the barcode that was scanned and saved in an array. It is correct.  
The black arrow is the release of the HTTP object.  
The orange highlight is where the loop 8 stops. In this example it is successful and returns a correct UUID.  
The red arrow shows the JSON object was released.  
The green is the UUID again.

Now the next iteration:  

[![image](images/5548_002_eb5c77e6272aeffb5c87f495027d675ba0bdcc7a.png)

image1228×598 47.6 KB](images/5548_002_eb5c77e6272aeffb5c87f495027d675ba0bdcc7a.png "image")

  
Always iteration 8 (yellow).  
Barcode looks like it was imported correctly.  
HTTP object released.  
Seems the JSON gets stuck when pulling from the property. I have checked the JSON it is in proper form from the HTTP object. Really just hits a wall and the whole method breaks without aborting or notification or cleanup…

Good call on task manager. I monitored memory but did not see any huge jump. There was a slight blip in the line when this began, I have 16GB of memory and if software sets memory limits locally I still might overflow the app limit without registering much on system (seen this before).

---

## [Reply #4] Kyle (@KAVIV)
*Posted: 2025-02-13T19:48:25.610Z*

Wanted to update with a work-around…

I am saving the JSON as a string and used StrFind to find the first [“id”:] substring. Then I use StrMid to pull the UUID from there.

![image](images/5548_001_7a77f23efb6904a30f7eca7f803b946ec432a121.png)

This takes the HSL JSON library out of the equation. The first test worked through 8 (I’ll test more next).

I never did get to the bottom of the root cause of the error, but wanted to share the (very VBA-like) workaround…

This has piqued my curiosity, and I’d be happy to still troubleshoot with ideas just so we might have a better understanding of the WHY here.

Thanks mnewsom for your help!

---

## [Reply #5] Matt Newsom (@mnewsom)
*Posted: 2025-02-18T15:57:23.622Z*

Interesting! Glad you were able to find a work around.

Guessing you ruled out any possibility of the 7th tube/sample having some unique value that is causing an error already? e.g. ran different tubes, swapped the order, or changed any mock data?

That’s about all I got though!

---
