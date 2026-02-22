# Reference for Error Codes?

- **Topic URL:** https://labautomation.io/t/reference-for-error-codes/6350
- **Topic ID:** 6350
- **Total Posts:** 11

---

## [Question #1] Allen Yun (@yhs.allen)
*Posted: 2025-07-29T18:03:32.033Z*

Is there a list of error codes that are recorded somewhere for easy reference?

We are trying to use the ALC to automatically train liquid heights for volumes <10uL but run into Main Error Code: 62 when adjusting i\_int\_ZLimit in the SearchForCLLD\_Z function. Default value is set to 3. Setting to 1 gives Main Error Code: 70 which is cLLD related, however setting the value to 0 gives us a new code that we have not seen before.

Pictures attached below for reference. Thank you!

[![image](images/6350_001_6306a73a8f61ee36d9c40cd04b91667dec10c7f1_2_690x160.jpeg)

image1920×447 110 KB](images/6350_001_6306a73a8f61ee36d9c40cd04b91667dec10c7f1_2_690x160.jpeg "image")

  

[![image](images/6350_002_f28a08a06a031369877d6fba119d98f8c5abc7fe_2_690x262.jpeg)

image1607×612 121 KB](images/6350_002_f28a08a06a031369877d6fba119d98f8c5abc7fe_2_690x262.jpeg "image")

  

[![image](images/6350_003_11c811e98d424dafa50c78bf6a9a6ec43ff4c094_2_690x128.jpeg)

image1722×320 86.4 KB](images/6350_003_11c811e98d424dafa50c78bf6a9a6ec43ff4c094_2_690x128.jpeg "image")

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-07-29T18:41:55.586Z*

Hi [@yhs.allen](/u/yhs.allen) ,

Error 62 is a Z step loss error. Setting the i\_int\_ZLimit parameter only affects the amount of pushback the channels allow. Setting it to 0 on Vantage basically set this to the most sensitive level so the base tension of the channel likely threw the step loss. I would recommend not tweaking anything in the ALC method otherwise you risk damaging your channels.

Unless the labware is a PCR plate and is sitting on the 96 well PCR module, you are likely not going to be able to define heights for volumes < 10uL. For that method, 10uL is likely the lower limit depending on the labware in question.

The error 70 (No liquid level found) is already an indication that the volume is below the detection level for the teaching needle.

---

## [Reply #3] Allen Yun (@yhs.allen)
*Posted: 2025-07-29T19:03:09.239Z*

Thank you that makes sense.  
This actually is an Eppendorf TwinTec PCR plate and so we are trying to train on volumes less than 10uL. Would this need to be done manually or can we still use the ALC on this since it’s a PCR?

We initially just removed the minimum height allowed via the custom dialog from 10uL down to 1uL but ran into the same SearchForCLLD\_Z error so we assumed it had to do with limitations of the function itself.

[![image](images/6350_001_f33b77f5484e39bf1048864866d30b6b006317c0_2_690x373.jpeg)

image1289×697 110 KB](images/6350_001_f33b77f5484e39bf1048864866d30b6b006317c0_2_690x373.jpeg "image")

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-07-29T19:52:17.052Z*

Hi [@yhs.allen](/u/yhs.allen) ,

I would recommend manually setting those values, although the data may not be as useful. The difference in height from 10uL to say 9uL is likely smaller than the minimum movements that the channels can be return (0.1 mm step distance). You are also going to start running into detection limitations sub 10uL as well. Even with very conductive liquids, the grounding starts to break down.

---

## [Reply #5] Allen Yun (@yhs.allen)
*Posted: 2025-07-29T20:25:00.410Z*

What would be the root cause if we go from 10uL to 5uL and still run into an Error 62? Because this gap is >0.1mm I don’t see it being because of that.

---

## [Reply #6] pud (@pud)
*Posted: 2025-07-29T20:43:17.311Z*

What’s this dialog? Part of the new Venus or just a smt I haven’t encountered before?

---

## [Reply #7] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-07-29T20:53:08.630Z*

Hi [@yhs.allen](/u/yhs.allen) ,

5uL is not very large so the channel is bottoming out before it detects the liquid.

---

## [Reply #8] Henning Gram Hansen (@HenningGramHansen)
*Posted: 2025-08-04T13:49:19.438Z*

![](images/6350_001_48.png) yhs.allen:

> Is there a list of error codes that are recorded somewhere for easy reference?

[@BrandonBare\_Hamilton](/u/brandonbare_hamilton) I would also like to know where to find a list that describes all error codes. Please share, if possible.

---

## [Reply #9] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-08-04T14:22:22.277Z*

Hi [@HenningGramHansen](/u/henninggramhansen) ,

If you right click on any of the ML\_STAR step commands and select *What’s this?* it will open the help menu for that command.

[![image](images/6350_001_0fcff11bb0216e0f2e7ff0552ae109e4b2423818.png)

image451×189 13.6 KB](images/6350_001_0fcff11bb0216e0f2e7ff0552ae109e4b2423818.png "image")

From there you can click on the *General step result format…* link.

[![image](images/6350_002_50ff8283c3eb2e11a84f43de8bf761957b4967b4.png)

image1045×545 23.6 KB](images/6350_002_50ff8283c3eb2e11a84f43de8bf761957b4967b4.png "image")

In that page click on the *MainErr* link to open up a list of all the Main errors.  

[![image](images/6350_003_23ce8bb030d5303e4c200dd47d176632d1eab3be.png)

image798×752 34.3 KB](images/6350_003_23ce8bb030d5303e4c200dd47d176632d1eab3be.png "image")

These are the error codes that you are going to encounter with normal operation of your system and should match the descriptions that the error handling dialog shows.

[![image](images/6350_004_cfcd2d54057bdd92d7fd8f3b8a66b0594d996c92_2_690x448.png)

image1528×994 63.8 KB](images/6350_004_cfcd2d54057bdd92d7fd8f3b8a66b0594d996c92_2_690x448.png "image")

---

## [Reply #10] Henning Gram Hansen (@HenningGramHansen)
*Posted: 2025-08-11T08:35:18.620Z*

Thanks - that is very informative! Are you able to provide a similar list with a description of the “SlaveErr” codes?

---

## [Reply #11] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-08-12T17:53:08.082Z*

Hi [@HenningGramHansen](/u/henninggramhansen),

Here is a list of STARline error codes: [STARline Errors.xlsx :: Hamilton](https://download.hamiltonsupport.com/wl/?id=es6np1R4TAOKd8G6iR7Ubadqoj9d9CpO)

Thank you,  
Dan

---
