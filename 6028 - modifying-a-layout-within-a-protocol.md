# Modifying a layout within a protocol

- **Topic URL:** https://labautomation.io/t/modifying-a-layout-within-a-protocol/6028
- **Topic ID:** 6028
- **Total Posts:** 11

---

## [Question #1] NFred (@NFred)
*Posted: 2025-05-13T06:46:36.600Z*

Is there a way to have a “master” layout with for example the tip carriers defined, but so that when starting a protocol you could then and there define plate types and locations? Now we are stuck with each protocol having their own, almost similar layout. Thanks!

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-05-13T13:16:12.097Z*

Hi [@NFred](/u/nfred),

This is certainly possible, and a commonly used process for handling multiple systems/methods that are similar in layout minus a few adjustments. You could go as far as having a completely empty Deck Layout and adding all Labware at runtime, if desired. Refer to this [thread](https://labautomation.io/t/can-labware-types-be-set-as-variables/1018) for some libraries/techniques regarding how to pull this off. The link to the HSLLabwrAccess library is invalid and I am not able to edit it, so I’ve re-linked it here: [HSLLabwrAccess V204.zip :: Hamilton](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FHSLLabwrAccess%20V204.zip&mode=grid).

Thank you,  
Dan

---

## [Reply #3] NFred (@NFred)
*Posted: 2025-05-14T08:05:35.422Z*

Thanks so much, I will dig in to this.

---

## [Reply #4] Pascal Houtzager (@Pascal)
*Posted: 2025-05-14T08:43:39.889Z*

In the past I experimented with this, but in the end I found it a bit tedious.

What I did was to create a master deck (Deck\_Master.lay) and I had an external file with the run info. If that run needed a carrier, I simply put in the carrier name in the file and the plates it needed, and via the dev lib I used it to add labware on specific X and Y and Z coords.

Worked great, but in the end I had to teach all positions anyway and it was a layer of complexicity I did not like. But if you like to go into that route

Create master deck  
Create deck with all the trimmings and teach all. Note all X Y Z  
For each method create a runlist.csv that stores this data  
At the start of the run, dynamically built your deck

Pascal

---

## [Reply #5] Kalpesh Gupta (@Kalpesh)
*Posted: 2025-05-14T17:55:00.868Z*

we do this all the time. we use the dev library and add remove carrier and plate and any labware uncluding Tips on the fly once the method start. u can have an excel file with all the details or u hardcord them in the start of the method.

---

## [Reply #6] Newbie (@Newbie)
*Posted: 2025-06-07T13:49:58.412Z*

Hello everyone,

Is it possible to edit labware coordinates (x, y and z) with HSL code inside Hamilton Method Editor? A function like DevGetLabwarePosition for editing coordinates and save in the layout file.

Thank you

---

## [Reply #7] Matthew Smith (@MatthewSmith_Hamilton)
*Posted: 2025-06-09T14:27:58.634Z*

Hello,

This can be done with the labware access hsl library:  

[![image](images/6028_001_52ffe2055caec5918237f41864a98a40c1817ad1.png)

image418×470 6.98 KB](images/6028_001_52ffe2055caec5918237f41864a98a40c1817ad1.png "image")

  
Various features of the deck layout can be altered and saved as long as the deck layout remains closed in any and all instances of the method editor in the background. The deck layout is saved with either of the “save changes” command seen in the image above.

Matt

---

## [Reply #8] Newbie (@Newbie)
*Posted: 2025-06-11T09:44:15.426Z*

Hello,

Thank you very much. It works like a charm.

---

## [Reply #9] NFred (@NFred)
*Posted: 2025-06-18T07:39:35.759Z*

Getting back to this. I have problems with the “AddLabwareToTemplateSite”-function. I get a “cannot get template data” both on my own test method and the library’s demo method, it’s like Venus can’t access the template file or something?

[![Screenshot 2025-06-18 103427](images/6028_001_16b0b713f36173e637056d43ad6168046851964e_2_690x416.png)

Screenshot 2025-06-18 1034271549×935 48.9 KB](images/6028_001_16b0b713f36173e637056d43ad6168046851964e_2_690x416.png "Screenshot 2025-06-18 103427")

  

[![Screenshot 2025-06-18 103515](images/6028_002_fc5b44118ec3cd09ea63ef4df731b8e2cd3b25f5_2_690x279.png)

Screenshot 2025-06-18 1035151564×633 120 KB](images/6028_002_fc5b44118ec3cd09ea63ef4df731b8e2cd3b25f5_2_690x279.png "Screenshot 2025-06-18 103515")

Thanks!

---

## [Reply #10] Sorro (@Sorro)
*Posted: 2025-06-18T08:09:45.119Z*

I guess your path is missing the double slashes.

---

## [Reply #11] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-06-18T15:06:19.436Z*

Hi [@NFred](/u/nfred),

There was an update to the LabwrAccess library for use in VENUS 6 and later specifically for this function (AddLabwareToTemplateSite). The updated library installer can be found here: [HSLLabwrAccess v3.0.zip :: Hamilton](https://download.hamiltonsupport.com/wl/?id=agBawlVjoVSRLpOrjdbg1g2hj2xO4tse).

Thank you,  
Dan

---
