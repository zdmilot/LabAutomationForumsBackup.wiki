# Dynamically change the barcode mask for tip racks

- **Topic URL:** https://labautomation.io/t/dynamically-change-the-barcode-mask-for-tip-racks/984
- **Topic ID:** 984
- **Total Posts:** 4

---

## [Question #1] Starrif2263 (@Starrif2263)
*Posted: 2023-01-21T19:46:38.939Z*

Hello,

I am running a protocol that uses sterile and non steril tips. I would like to check the correct tips are loaded at the beginning of the protocol. I could use different carriers for the tips, but i was wondering if it was possible to assign barcode masks to a tip rack. The user would select the tip type, and it would assign the barcode mask. During the loading, the autoload would check for new assigned barcode mask and if it’s not matching, flags the error.

Thanks for any suggestions.

---

## [Reply #2] Julian (@Julian)
*Posted: 2023-01-23T06:40:40.682Z*

If I understand your question correctly, you’re asking whether it’s possibel to dynamically change the barcode mask of a labware while a method is running? This can be done with the HSLDevLib. It contains a function called “DevSetBarcodeData” (and a few variants with different input options): “Sets the barcode mask for the instance of labware at a position.” I haven’t used it myself, but from the description I’d say it does what you want to do.  
I hope this helps.

---

## [Reply #3] Starrif2263 (@Starrif2263)
*Posted: 2023-01-24T03:08:59.566Z*

Thanks Julian for your suggestion. I have tried the DevLib but it didnt work for me. I could be doing something wrong. However, the labware barcode mask is set in the .lay file , while the Devlib makes modifications in the .hsl. I am wondering if that is my issue. When the autoload scans the barcode, does it uses the barcode mask of the .lay file or does it use the value assigned in the .hsl file?

There is work-around my problem, like loading labware in different carriers, but I was wondering if they were other solutions.

Thanks

---

## [Reply #4] Julian (@Julian)
*Posted: 2023-01-24T09:07:50.929Z*

That’s unfortunate that it doesn’t work for you, can you post a screenshot of the code where you use the DevLib command? Just to exclude that there’s a mistake there (i.e. barcode masks being set for the individual sequence positions rather than for the whole rack).

Here’s an example that works for me (in simulation at least, unfortunately I can’t test it on a system atm):  
![image](images/984_001_819fadb0f864703a041896f8ac5d6a9ead090050.png)  
This example traces the original barode mask from the .lay file in the first trace statement and the new mask in the second trace statement.

---
