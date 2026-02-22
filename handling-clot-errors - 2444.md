# Handling Clot Errors

- **Topic URL:** https://labautomation.io/t/handling-clot-errors/2444
- **Topic ID:** 2444
- **Total Posts:** 12

---

## [Question #1] Wes (@Wes)
*Posted: 2023-11-15T18:51:12.326Z*

During our blood extraction method, we occasionally have samples that have clots during transfer from source tube to a deep well plate. The default error handling for clot errors is not desired. Is it possible to eject the tip that detected a clot, get a new tip and try aspirating from that same source tube again? If it is possible, how would I go about doing that?

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2023-11-15T21:06:49.358Z*

Hi [@Wes](/u/wes) ,

Short answer is this can be handled using User Error Handling and setting the recovery to be Cancel. I have put together an example that should help explain the steps better that can be downloaded from the link below:

<https://download.hamiltonsupport.com/wl/?id=RNr77f5XpZ7rdvaKF4POmJjxIo1aEE4J>

The example method is configured such that you can specify the number of retries it will make before moving on.

I hope this helps!

---

## [Reply #3] Huajiang Wei (@Huajiang)
*Posted: 2023-11-15T23:40:48.652Z*

I share another handling way that my colleague did, which I think was easier. Set default error handling of clot to **exclude** in aspirate step, then clotted sample will be excluded or skiped when dispensing, and all other samples will be transfered to right positions. With step of get channel exclude state in Miscellaneous, you can get pattern of exclude channels and step data of recovery details. Using the pattern, and the sequences for pipetting (without any modification), you can do other operation on the clotted samples after picking up new tips.

---

## [Reply #4] Wes (@Wes)
*Posted: 2023-11-16T14:03:18.397Z*

Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) thank you for responding. I was able to download the example file, but I’m having trouble opening the method after importing the pkg file. I keep getting this vague error, screenshot below.

![image](images/2444_001_91d5f26a30360a11c422b17c3419343d0a4a53d1.png)

---

## [Reply #5] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2023-11-16T14:50:10.353Z*

Hi [@Wes](/u/wes) ,

My apologies. It seems one of the libraries the method used was still in an older version of Venus that is causing that issue. Importing this pkg for the Channel Patterns Library and overwriting what you have on your computer will fix the issue. Easiest way to ensure it is updated is to delete the folder “C:\Program Files (x86)\HAMILTON\Library\Channel Pattern” prior to importing the pkg below.

<https://download.hamiltonsupport.com/wl/?id=WVi4wfQoEDcBOc4ALyxloPTYHQ0Ed08j>

---

## [Reply #6] Wes (@Wes)
*Posted: 2023-11-16T16:29:12.061Z*

Thank you [@BrandonBare\_Hamilton](/u/brandonbare_hamilton)! I’ll have to test this out!

---

## [Reply #7] Kees (@Kees)
*Posted: 2024-02-05T16:15:33.048Z*

Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton),

Similar to this error-handling, I’m looking for a way to handle insufficient liquid errors, based on this error first able to repeat the aspirate step (general error handling with changes submerge depth), followed by the ‘Exclude’ option, in such a way that the target sequence is still in place for the correct samples (currently, target sequence is not modified accordingly, leading to incorrect transfers). And as a bonus, mapping the non-transferred samples. Do you have a fix for this?

Kind regards

---

## [Reply #8] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-02-05T17:35:41.548Z*

Hi [@Kees](/u/kees) ,

Using the same logic from the example method above, you can do some of these custom error handlings based on the error codes returned. See below a list of the Main Error codes that the logic would use:

[![image](images/2444_001_e42dfe0cdf424ae3e72fa189a3649dcded71f2b0.png)

image916×1229 43.8 KB](images/2444_001_e42dfe0cdf424ae3e72fa189a3649dcded71f2b0.png "image")

For the submerge depth change, you would need to feed it into your aspiration step as an array of variables, so I would recommend setting the default values outside of the retry loop.

[![image](images/2444_002_a11af26a4fa7887f8ba9e73d6d36225b56309990_2_690x277.png)

image1116×449 44 KB](images/2444_002_a11af26a4fa7887f8ba9e73d6d36225b56309990_2_690x277.png "image")

  

[![image](images/2444_003_c479a53d69ae69db7d21d43d7abe303ba3a1bcc5.png)

image809×599 30.1 KB](images/2444_003_c479a53d69ae69db7d21d43d7abe303ba3a1bcc5.png "image")

Within the logic that sets the recovery based on error code, you can add the if statement for the Insufficient Liquid level error. Within that logic you can set the submerge depth to the retry depth for that channel.

[![image](images/2444_004_427d7b176d75317b6a801554c2616fb9282c3950.png)

image797×675 50.4 KB](images/2444_004_427d7b176d75317b6a801554c2616fb9282c3950.png "image")

You can use a different error handling based on the retry counter. Cancel is what my example uses, but if the loop = the total retry then you could go down the exclude route.

[![image](images/2444_005_3fe23beeb360fa742df2e070c291db05f94b76a1_2_517x366.png)

image997×708 66.8 KB](images/2444_005_3fe23beeb360fa742df2e070c291db05f94b76a1_2_517x366.png "image")

  

[![image](images/2444_006_f3a1f11f03d73f23a628be434c481c9698e7c355_2_517x351.png)

image930×631 43.5 KB](images/2444_006_f3a1f11f03d73f23a628be434c481c9698e7c355_2_517x351.png "image")

Using the following codes for recovery, you can build your own output file for Excluded wells.

![image](images/2444_007_65b58e8cfc0484d122f943ffb77c7ca5eb9ea7e3.png)  

[![image](images/2444_008_73d41a7f6eaa17d394a414ed91ac178c7bb21112_2_455x375.png)

image649×534 36.6 KB](images/2444_008_73d41a7f6eaa17d394a414ed91ac178c7bb21112_2_455x375.png "image")

---

## [Reply #9] Kees (@Kees)
*Posted: 2024-02-06T18:57:18.094Z*

Works like a charm, thanks!

---

## [Reply #10] Eric (@ehardiman)
*Posted: 2026-01-09T21:53:10.694Z*

Could you provide this method again? I am trying to currently get custom error recovery for clot detection on my method.

---

## [Reply #11] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2026-01-12T19:21:38.327Z*

Hi [@ehardiman](/u/ehardiman) ,

Try this link:

<https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Methods%2FClot%20Detection%20with%20Retry%20231115.pkg&mode=grid&download=1>

---

## [Reply #12] Eric (@ehardiman)
*Posted: 2026-01-12T20:16:26.792Z*

Was able to figure it out based on the screenshots earlier in the thread. Thanks for providing the example method

---
