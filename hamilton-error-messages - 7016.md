# Hamilton Error Messages

- **Topic URL:** https://labautomation.io/t/hamilton-error-messages/7016
- **Topic ID:** 7016
- **Total Posts:** 11

---

## [Question #1] David T (@trand16)
*Posted: 2025-12-16T16:54:25.484Z*

Hey, is there anywhere from Hamilton that I can get a document explaining these types of Hex error codes?

(0x28 - 0x2 - 0x803)  
(0x23 - 0x2 - 0x39)  
(0x28 - 0x1 - 0x804)

Thanks?

---

## [Reply #2] Pascal Houtzager (@Pascal)
*Posted: 2025-12-17T07:16:31.648Z*

Uhm, after years of working with Hamilton’s and Venus the only errors I get are actual errors described in a logfile. So if you could add a logfile (or just a screenshot from the log) when those errors happend, we can check for you.

Now it kinda looks like we’re about to have a Harry Potter moment and unfogging the future. But I have no clue what’s going on ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=14 ":slight_smile:")

---

## [Reply #3] David T (@trand16)
*Posted: 2025-12-17T11:14:19.858Z*

[@Pascal](/u/pascal) [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)

Hey thanks for the message, Pascal. So, actually, I think I’m more interested in the error descriptions displayed in the log files now that I think about it. Does Hamilton have a list of all possible error messages and possibly a list of potential causes for each error message? Sometimes the error message is descriptive enough for you to figure out what is going on, sometimes it is confusing.

So error descriptions like this:  

[![image](images/7016_001_313c956c1dc389c61ed937031f2125e0cec2067b.png)

image919×204 11 KB](images/7016_001_313c956c1dc389c61ed937031f2125e0cec2067b.png "image")

  

[![image](images/7016_002_1163aebbe75959bcad0f4368b47acd94180024c7.png)

image915×346 16.5 KB](images/7016_002_1163aebbe75959bcad0f4368b47acd94180024c7.png "image")

---

## [Reply #4] Pascal Houtzager (@Pascal)
*Posted: 2025-12-17T13:51:04.972Z*

It epnds, there is a difference in errors but it always comes down on understanding what is programmed. For example, a barcode error (just a simple reading error) can cause your datahandling to fail. The error message would then point towards your datahandling whilst in reality it is aimed towards your barcode reading.

There is this ErrLib in Venus, it also has the option GetErrDescription. Perhaps that’s one of interest for you.

Other errors should always be quite descriptive. Happy to help you if you have more questions.

(before I forget, imagine you are using 1 channels to aspirate. Channel 1 has an error. Then channel 2-8 will have an error called “Not Executed” which is technically not an error.)

---

## [Reply #5] David T (@trand16)
*Posted: 2025-12-17T14:24:48.151Z*

Hey,

Thanks for the message [@Pascal](/u/pascal)

We are able to get the error description into the log file. I was just curious if there is like a pdf of all possible error descriptions from Venus? If it has the possible causes of the descriptions as well, even better.

Thanks!  
David

---

## [Reply #6] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-12-19T14:02:07.501Z*

Hi David,

We don’t have one comprehensive document with all error types, but we can work on compiling what we have and start sharing that.

Please allow my team some time though - we can work on this in the new year!

Thank you,

Eric

---

## [Reply #7] max (@max)
*Posted: 2025-12-23T18:43:41.853Z*

maybe not helpful in your specific case, but still interesting:

[venuslibrarydocumentation.readthedocs.io](https://venuslibrarydocumentation.readthedocs.io/en/latest/RuntimeErrors.html)

### [Runtime Errors — Venus Documentation 0.1 documentation](https://venuslibrarydocumentation.readthedocs.io/en/latest/RuntimeErrors.html)

---

## [Reply #8] max (@max)
*Posted: 2025-12-23T18:47:12.167Z*

still has no specific information on your hex codes in its training set, but may be able to act as a troubleshooting buddy:

![]()
[Apollo](https://apollo.sudhagollapudi.com/)

![](images/7016_001_29db595684c5d7692d96fa7fdf446b3438f3e7fe_2_690x360.png)

### [Apollo | Your Lab Automation Superuser](https://apollo.sudhagollapudi.com/)

Apollo: AI-powered lab automation assistant for Hamilton, Tecan, and Opentrons. Get instant answers to protocols, troubleshooting, and optimization.

---

## [Reply #9] David T (@trand16)
*Posted: 2026-01-12T11:59:41.940Z*

Thanks yall! [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) [@max](/u/max)

---

## [Reply #10] Pascal Houtzager (@Pascal)
*Posted: 2026-01-19T08:27:20.863Z*

[@trand16](/u/trand16) if you are familliair with StepReturnValues there are alot of those documented. However, I included some screenshots from a document I am using for years now.

[![image](images/7016_001_f2986c93d1b6e92a8821e5e22e280a7e2aa7c640.png)

image1054×795 46.2 KB](images/7016_001_f2986c93d1b6e92a8821e5e22e280a7e2aa7c640.png "image")

  

[![image](images/7016_002_27e4cc9578e3366072377abdf292dffedaead254.png)

image1094×405 27.1 KB](images/7016_002_27e4cc9578e3366072377abdf292dffedaead254.png "image")

  

[![image](images/7016_003_d95468427aa586559aa7fdaa0bacd4894801a096.png)

image769×331 11.8 KB](images/7016_003_d95468427aa586559aa7fdaa0bacd4894801a096.png "image")

  

[![image](images/7016_004_0627cc5ccc15be0ca8f57b61da026bc792785f2c.png)

image744×498 24.3 KB](images/7016_004_0627cc5ccc15be0ca8f57b61da026bc792785f2c.png "image")

When I developed my own set of datahandling SMT’s I got these all in a PDF. But you can also look for these in the firmware refernce guides.

---

## [Reply #11] David T (@trand16)
*Posted: 2026-01-19T17:41:05.362Z*

Thank you [@Pascal](/u/pascal) !!

---
