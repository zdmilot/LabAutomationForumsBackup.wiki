# Channel variables for smart steps

- **Topic URL:** https://labautomation.io/t/channel-variables-for-smart-steps/1999
- **Topic ID:** 1999
- **Total Posts:** 11

---

## [Question #1] Nat (@Nat)
*Posted: 2023-08-14T23:29:16.112Z*

Hi all,

Is there a way to implement channel variables in the Microlab Star Smart Steps? I know how to implement channel variables for single steps but I was curious if there’s a library or tools to do the same for smart steps. I could use single steps in the method I am currently working on but the limitation of single steps (from what I could tell) is splitting volumes. I’m using Venus 4 btw.

Any help or advice is appreciated!

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-08-15T16:42:06.804Z*

Hi [@Nat](/u/nat) ,

Unfortunately, it is not possible to pass a channel pattern variable into a Smart Step, though the channels being used can be edited by checking enabled/disabled channels in the ‘Channel Settings…’ window.

![image](images/1999_001_296299a110421f5b4466b9ff914b99823ec029f6.png)

You could use If/Else statements in tandem with the Smart Steps to have a variable drive which instance of the Smart Step is called, and each instance can have a different set of channels active.

Thank you,  
Dan

---

## [Reply #3] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2023-08-15T18:14:12.962Z*

Hi [@Nat](/u/nat) ,

As long as you aren’t looking to do a complicated channel pattern across the plate, looping over the sequence will automatically alter the channel pattern for partial transfers. See below an example that has the controlling sequence set to 12 and includes the tip sequence within the loop. For the first loop it uses all 8 channels but the second loop only uses 4 to complete the 12 samples.

[![image](images/1999_001_5444584837ee497e75c0ee29fb751e702e814c25_2_690x230.png)

image1190×398 40.7 KB](images/1999_001_5444584837ee497e75c0ee29fb751e702e814c25_2_690x230.png "image")

[![image](images/1999_002_8d11cb24ce91c94d3f6ba892cd5768472eea8e9b.png)

image1741×347 14.6 KB](images/1999_002_8d11cb24ce91c94d3f6ba892cd5768472eea8e9b.png "image")

---

## [Reply #4] Hans-Otto (@yunghans)
*Posted: 2023-08-15T18:50:06.805Z*

We have got this from our Hamilton Nordic team which might solve your problem (picture)

Either your local Hamilton support can help directly or reach out to the nordics team to get some information about this library.

Good luck!

[![IMG_6466](images/1999_001_da52b5197a876d298741488de5d68d5a53e2de0d_2_690x379.jpeg)

IMG\_64661920×1055 404 KB](images/1999_001_da52b5197a876d298741488de5d68d5a53e2de0d_2_690x379.jpeg "IMG_6466")

---

## [Reply #5] Nat (@Nat)
*Posted: 2023-08-16T16:44:35.897Z*

Thank you [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) for the explanation!

Building off of this, is there also a way to split large volume in single steps using loop? For example, I want to transfer X uL with one 1000 uL tip (or any other tip size) where X is larger than the tip capacity?

---

## [Reply #6] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-08-16T17:44:05.224Z*

[@Nat](/u/nat) - Check the following post discussing exactly what you are looking for:

<https://forums.pylabrobot.org/t/5ml-channel-asp-disp-question/1058/3?u=nickhealy_hamilton>

The post links to a demo method and library function that will process volumes greater than tip/liquid class capacity and replicate into multiple transfers to that position. Let me know if you have additional questions.

Thanks.

-Nick

---

## [Reply #7] Nat (@Nat)
*Posted: 2023-08-17T12:31:17.607Z*

[@NickHealy\_Hamilton](/u/nickhealy_hamilton)

Thank you! I will check it out!

---

## [Reply #8] Cem (@Cem96)
*Posted: 2025-12-25T12:19:01.509Z*

Hey There,

same problem over here, could you post the link again. Adress seems to have changed.

Thanks ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=14 ":slight_smile:")  
Cem

---

## [Reply #9] KevinJ (@KevinJ)
*Posted: 2025-12-25T20:39:29.588Z*

Hello, I am new here. I do not see the button to create a new post. (Sorry, I know this is not the right place to ask but I can only reply here so far,)

Thank you!

---

## [Reply #10] Nick Healy (@NickHealy_Hamilton)
*Posted: 2025-12-29T16:16:47.902Z*

Hi [@Cem96](/u/cem96)

I am unable to edit my previous posts once they reach a certain age. [@Stefan](/u/stefan) do you mind repairing the URL?

Thanks.

-Nick

---

## [Reply #11] Cem (@Cem96)
*Posted: 2025-12-30T06:43:06.173Z*

Hey Nick,

I’ve found it ![:partying_face:](https://labautomation.io/images/emoji/twitter/partying_face.png?v=14 ":partying_face:")

![](images/1999_001_48.png)
[5ml channel asp/disp question](https://labautomation.io/t/5ml-channel-asp-disp-question/1058) [Hamilton (Venus)](/c/hamilton-venus/7)

> I need to transfer variable volume which could range from 0.5ml to 15ml using 5ml channel but I don’t see smart step for 5ml channel. Does that mean I’ve to add many if/else to figure out the loop for transferring more than tip capacity volume? For 1ml channels, smart step figures out if the volume is more than 1ml and it will do multiple asp/disp by itself.

The HighVolumeHelper saved me a lot of work, thanks again.

Cem

---
