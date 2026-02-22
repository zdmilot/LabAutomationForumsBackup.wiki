# Failed TADM install

- **Topic URL:** https://labautomation.io/t/failed-tadm-install/6957
- **Topic ID:** 6957
- **Total Posts:** 8

---

## [Question #1] Brad (@BLarson31)
*Posted: 2025-12-02T17:25:03.462Z*

Hey everyone,

One of our STARlet computers was just refreshed and is now running Win11 and Venus 6 and I’m running into this install error when trying to install TADM feature 5.1 - 4.2.0.4062. It appears to go through the full install just fine, then upon hitting finish I’m getting this error message. This is the first time we’ve tried to install TADM on either Win11 or V6 so I’m not sure if it’s potentially incompatibility issue. It “works” on my computer, albeit I only run things in sim on my computer and have never hooked up to an instrument, and I moved from V4 to V6 after TADM was already installed. But I’m able to manipulate curves anyway. Hope someone has some insight.

[![failed tadm install](images/6957_001_3dc63ad8cebe17d6b150f319b419a1bfc5ce6a8e_2_690x413.jpeg)

failed tadm install1652×990 176 KB](images/6957_001_3dc63ad8cebe17d6b150f319b419a1bfc5ce6a8e_2_690x413.jpeg "failed tadm install")

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-12-02T17:29:19.572Z*

TADM is included with VENUS 6 and up by default so no additional installer needs to be run.

---

## [Reply #3] Brad (@BLarson31)
*Posted: 2025-12-02T18:02:29.614Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)  
Ah that was definitely new news to me. Is the TADM data stored somewhere other than liquid editor now? I’m still unable to view it there, monitoring is turned on in system configuration and it’s also turned on in STAR service.

Thank you!

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-12-02T18:43:05.888Z*

You may have to reinstall VENUS then on a clean setup or at least rename Hamilton\Config folder before reinstalling VENUS 6. Somehow it didn’t get activated.

Which version of VENUS 6 are you using?

---

## [Reply #5] Brad (@BLarson31)
*Posted: 2025-12-02T18:59:49.918Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)  
We’re on v6.2.2.4006. This is a fresh install on a new computer, although our instrument department did the install and they may have backed up and transferred some configuration files, I’d have to try and confirm that. Everything else functions fine so I presume we wouldn’t want to rename the Config folder?

---

## [Reply #6] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-12-02T19:15:08.658Z*

I meant to rename the current Config folder prior to the reinstall so that it gets set up properly. I checked internally and in instances where this happened with 6.2, a reinstall corrected it.

---

## [Reply #7] Brad (@BLarson31)
*Posted: 2025-12-03T13:10:14.434Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)  
A fresh install didn’t appear to work. Interestingly enough I did sort of force the separate TADM to install. I was just poking around troubleshooting, and I ran the install and let it finish, then killed the program via task manager before the error message showed. This appears to install it somewhat and the TADM column in liquid editor returns. Monitoring and editing the curves appears to work perfectly.

---

## [Reply #8] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-12-03T14:23:22.486Z*

Glad it’s working now! Thanks for the follow up!

---
