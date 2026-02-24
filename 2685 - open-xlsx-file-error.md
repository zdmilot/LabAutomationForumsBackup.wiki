# Open .XLSX File Error

- **Topic URL:** https://labautomation.io/t/open-xlsx-file-error/2685
- **Topic ID:** 2685
- **Total Posts:** 8

---

## [Question #1] hoai nguyen (@chips-a-hoai)
*Posted: 2024-01-03T17:57:42.757Z*

Has anyone encountered this error code when opening an .xlsx using venus:

“Provider cannot be found. It may not be properly installed. (0x23 - 0x2 - 0x39)”

This works on one computer and not the other. Same exact code. I am 99% sure that it’s a Microsoft Server issue.  
Looks like I cannot create new .xlsx files using Venus. .csv files works fine.

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-01-03T18:19:57.394Z*

Hi [@chips-a-hoai](/u/chips-a-hoai) - What version of VENUS are you running?

-Nick

---

## [Reply #3] hoai nguyen (@chips-a-hoai)
*Posted: 2024-01-03T18:25:10.259Z*

Venus 4.6

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-01-03T19:05:11.782Z*

If I had to make a guess, it could be possible that some installation configuration files got overwritten with an pkg import, from a method written in a pre-VENUS 5 environment. This can happen if you have ‘include Hamilton files’ checked on import.

Can you send me the following file?

[![image](images/2685_001_8abb37bc8e12e725681aedec8533c70745f121ed_2_517x165.png)

image835×267 17.7 KB](images/2685_001_8abb37bc8e12e725681aedec8533c70745f121ed_2_517x165.png "image")

This will inform me if your file connection settings got overwritten to a version prior to VENUS 5, where xlslx format was not natively supported. You can upload the file [here](https://download.hamiltonsupport.com/wl/?id=xdJkQMcBgMSmQYsZmyPmUwLwsjnqauX1) (password Forumshare1)

If this winds up being the case I would recommend running a VENUS software repair. If not, you may need to uninstall and reinstall the Microsoft Access database engine driver, which is present in the VENUS 5 installation media.

If you feel hesitant about either of the above, please feel encouraged to reach out to your local applications support team!

Thanks.

-Nick

---

## [Reply #5] hoai nguyen (@chips-a-hoai)
*Posted: 2024-01-03T20:40:24.520Z*

![](images/2685_001_48.png) NickHealy\_Hamilton:

> Forumshare1

uploaded.

---

## [Reply #6] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-01-03T20:56:11.717Z*

The connection string config looks fine. I would uninstall and reinstall the Microsoft Access database engine. I dropped the installer in the shared folder.

[![image](images/2685_001_bdad47d19e1a742cee9b0ebe5463683d7fbc25d5.png)

image1263×343 19.9 KB](images/2685_001_bdad47d19e1a742cee9b0ebe5463683d7fbc25d5.png "image")

Hope that solves it. Thanks.

-Nick

---

## [Reply #7] hoai nguyen (@chips-a-hoai)
*Posted: 2024-01-03T21:00:00.228Z*

Thank you. That resolved the issue.

---

## [Reply #8] labrat (@labrat)
*Posted: 2025-05-27T17:16:10.363Z*

> Hi Nick, would you be able to reshare this? I believe I may be having the same issue.

Belay that, found the access installer in my venus installer folder. For those that may end up at this thread later, a) might still be worth resharing, and b) installing 64 bit office products is what goobered my access setup. Wish I’d found this before my 3 days of error hunting, but that’s neither here nor there.

---
