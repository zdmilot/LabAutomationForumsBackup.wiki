# LVK Current Version

- **Topic URL:** https://labautomation.io/t/lvk-current-version/4228
- **Topic ID:** 4228
- **Total Posts:** 9

---

## [Question #1] Lost_in_Automation (@Lost_in_Automation)
*Posted: 2024-08-05T15:45:11.867Z*

I am wondering if my lab has the current LVK software. This is the version of the software that came with our LVK:  
![LVK Version](images/4228_001_8f08bb0f3ff5fa1ced15722ffeca0c6040be21d6.jpeg)

If this isn’t the latest software, where could I download the newest version?

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-08-05T15:47:35.507Z*

That is the most recent version. The installer version is 3.1.

---

## [Reply #3] Lost_in_Automation (@Lost_in_Automation)
*Posted: 2024-08-05T16:08:14.363Z*

I asked that question because I am receiving the following error when working with the LVK:  
![LVK_Error](images/4228_001_20b198220df7c2dbfaf6cdbab7703292d608fe8c.jpeg)

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-08-05T16:48:16.173Z*

Can you please provide more information? When do you encounter the error?

VENUS version, OS version, lVKUIlog.txt indicated in the error message, etc. would be helpful.

You can upload files [here](https://download.hamiltonsupport.com/wl/?id=ztUaBHqQBnYresCYx5l1CG5rosE3ToFQ). Password is Hamilton23.

Thank you,

Eric

---

## [Reply #5] Lost_in_Automation (@Lost_in_Automation)
*Posted: 2024-08-05T17:17:17.113Z*

All relevant files are uploaded.

---

## [Reply #6] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-08-05T19:27:32.821Z*

Hi [@Lost\_in\_Automation](/u/lost_in_automation),

Thank you for uploading the files. The issue you’re having is due a patch required in order for the LVK to work correctly with VANTAGE installs.

Documentation on how to download/setup the patch can be found at this [link](https://download.hamiltonsupport.com/wl/?id=mVJMig9PDSoQ9yjX7HazfMHnncFIDDNM).

In case there are issues with the download link in the documentation, you can alternatively use this [link](https://download.hamiltonsupport.com/wl/?id=y1eEGiuxzAZtwDS2l3KEkAVOZeyg6QX9) to download the patch.

Let us know if you run into any issues during setup.

Thank you,  
Dan

---

## [Reply #7] Lost_in_Automation (@Lost_in_Automation)
*Posted: 2024-08-06T14:28:27.920Z*

Thank you [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) and [@DanHartman\_Hamilton](/u/danhartman_hamilton)! This fixed my issue!

---

## [Reply #8] UCantBcereus (@UCantBcereus)
*Posted: 2024-08-06T14:58:46.365Z*

[@DanHartman\_Hamilton](/u/danhartman_hamilton), is this patch necessary a Vantage running Venus 6? Or only on Vantages running Venus 4/Venus 5 VOV?

---

## [Reply #9] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-08-06T15:12:23.171Z*

Hi [@UCantBcereus](/u/ucantbcereus),

This patch is required for any version of VENUS/VoV when using the LVK with a VANTAGE.

Thank you,  
Dan

---
