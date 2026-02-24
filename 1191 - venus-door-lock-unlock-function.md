# Venus Door Lock/ Unlock Function

- **Topic URL:** https://labautomation.io/t/venus-door-lock-unlock-function/1191
- **Topic ID:** 1191
- **Total Posts:** 27

---

## [Question #1] Stefan Golas (@Stefan)
*Posted: 2023-03-08T15:51:42.285Z*

Does Venus have a way to control the locking or unlocking of the enclosure door?

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) [@WilliamCham\_Hamilton](/u/williamcham_hamilton)

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-03-08T15:53:29.157Z*

Which platform? On a STAR?

---

## [Reply #3] Stefan Golas (@Stefan)
*Posted: 2023-03-08T15:53:42.568Z*

Yes a STAR

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-03-08T15:58:42.290Z*

Open the VENUS Method Editor and go to the Menu → Tools → System Configuration Editor. Select ML\_STAR and go to the Instrument configuration section. For the automatic locking of front cover, select Enabled as shown below:

![sysconfig.png](images/1191_001_sysconfig.png)

There is a simple VENUS command to Lock/Unlock the Front Cover (Single Step) in the ML\_STAR steps:

![image](images/1191_002_c112df542249a18a8ba55db57581080aa4ecb91c.png)

​In general, it is recommended to add a Front Cover Lock command at the start of the method, set it to Unlock just prior to any user output to allow an operator to access the deck, and then immediately set to Lock after.

---

## [Reply #5] Stefan Golas (@Stefan)
*Posted: 2023-03-08T15:59:00.828Z*

Thanks!

---

## [Reply #6] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-03-08T16:00:32.165Z*

Instrument Cover Monitoring also needs to be enabled via the Service Software. This is typically set up by the Field Service Engineer - if you need assistance with this, please reach out to me directly.

​If Instrument Cover Monitoring is disabled in Service Software but Cover Locking is enabled in VENUS System Configuration, then you would get this error:

![image](images/1191_001_ba9527b73f0ad7fae7ad87a334c8eac25ecf6c21.png)

---

## [Reply #7] Kalpesh Gupta (@Kalpesh)
*Posted: 2023-03-09T15:11:13.721Z*

this is for general use or pyhamilton?

---

## [Reply #8] Stefan Golas (@Stefan)
*Posted: 2023-03-09T15:30:44.928Z*

I have an industry contact inquiring about integrating it into PyHamilton

---

## [Reply #9] UCantBcereus (@UCantBcereus)
*Posted: 2023-07-06T16:07:09.394Z*

Hi All. I would like to ask a similar question, but for the Vantage platform. We would like for the Vantage Loading Tray to remain closed when the instrument is off. Normally, when power is turned off, the loading tray door will automatically open based on its weight.

Is it only possible to do this when the Vantage is on? I know how to lock the tray with the Vantage Library for VOV when it is on.

Thanks!

---

## [Reply #10] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-07-06T16:33:50.528Z*

There is not a locking mechanism or pin that will hold the loading tray closed while there is no power to the system. The loading tray is lifted by motors that will only keep the tray up while powered.

-Nick

---

## [Reply #11] UCantBcereus (@UCantBcereus)
*Posted: 2023-07-06T17:12:49.717Z*

Thanks for confirming [@NickHealy\_Hamilton](/u/nickhealy_hamilton) , I appreciate it!

---

## [Reply #12] iap (@iap)
*Posted: 2023-08-04T22:01:42.843Z*

Following up on this, is there a way to automatically enable door unlock on a user requested pause? Or in general define actions when a pause is triggered?

---

## [Reply #13] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-08-07T13:32:57.697Z*

There is not a means of globally configuring actions or steps that automatically occur after a user pauses a run from run control.

For VANTAGE, once run control is paused, launching the pipettor control panel will automatically unlock the front cover and lower the loading tray.

For STAR, if using cover monitoring, the front cover cannot be manually unlocked during a run. It would need to be programmatically unlocked/locked mid-run as part of the method, typically accompanied with a custom dialog that pauses the run.

Thanks.

-Nick

---

## [Reply #15] Manuel (@Manuel)
*Posted: 2024-03-28T13:02:07.577Z*

Hello. I would like to continue this thread with a similar question. In my case the option “Automatic locking of front cover” is not clickable and always on “enabled”. Is there a way to make this option changeable so i can set it on “disabled”?  

[![image](images/1191_001_9c2ba2347158e2e2cf5c725329ae5c5cf5b454eb.png)

image749×47 2.6 KB](images/1191_001_9c2ba2347158e2e2cf5c725329ae5c5cf5b454eb.png "image")

Regards Manuel

---

## [Reply #16] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-03-28T13:22:51.187Z*

Hi [@Manuel](/u/manuel) ,

Can you confirm the version of VENUS and system type you are working with? That helps narrow down your options.

---

## [Reply #17] Manuel (@Manuel)
*Posted: 2024-03-28T13:46:56.483Z*

Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton)

Thanks for your reply.

Version: 4.5.0.7977  
Platform Starlet

---

## [Reply #18] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-03-28T14:39:08.680Z*

Hi [@Manuel](/u/manuel),

By chance, do you have the Authentication System enabled in System Config Editor for your VENUS install? See below:

[![image](images/1191_001_edb1b57e2e392d5ca479a8a69d8ac904d1e8c314.png)

image727×94 7.25 KB](images/1191_001_edb1b57e2e392d5ca479a8a69d8ac904d1e8c314.png "image")

If so, only users in the Administrator or Lab Service Group are allowed to change the “Automatic locking of front cover” setting. Note that this is the case whether using Operating System or Hamilton Authentication System.

If not, please upload your “ML\_Starlet.cfg” file to this [link](https://download.hamiltonsupport.com/wl/?id=9mCuOgzFK7RiJYvp7h8thlc8Vd2YvyTN). This file can be found in the “HAMILTON\Config” folder.

Thank you,  
Dan

---

## [Reply #19] Manuel (@Manuel)
*Posted: 2024-04-03T05:36:33.445Z*

Hi [@DanHartman\_Hamilton](/u/danhartman_hamilton)

I sent you two config files I found in the folder.

Thank you,  
Manuel

---

## [Reply #20] Wali Malik (@walimmalik)
*Posted: 2024-04-04T17:16:58.508Z*

Hi [@DanHartman\_Hamilton](/u/danhartman_hamilton) a related question, if we are integrating hamilton STAR on an integrated system with an e-stop, what do we need to enable in the venus software to allow for the e-stop to trigger?

Thanks!

---

## [Reply #21] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-04-04T18:31:20.697Z*

Hi [@Manuel](/u/manuel),

Thank you for uploading the config files. Both files are valid and work correctly on my end. As it stands, the only way I’ve found to disable the locking setting as you’ve shown is by using the Authentication system in VENUS. I will continue to investigate and will follow up with any new information I find.

Thank you,  
Dan

---

## [Reply #22] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-04-04T18:32:01.785Z*

Hi [@walimmalik](/u/walimmalik),

When we setup external e-stop systems, the style of e-stop we use works on the hardware level to cut power to the system itself. As such, there aren’t any settings to adjust in the VENUS software itself to allow for e-stop functionality.

Thank you,  
Dan

---

## [Reply #23] Manuel (@Manuel)
*Posted: 2024-04-05T06:38:08.686Z*

Hi [@DanHartman\_Hamilton](/u/danhartman_hamilton)

could you please precise that? In my case none of the Authentication options “Hamilton Authentication Systems” or “Operating System” enables the option to disable the “Automatic locking of front cover”.  
In addition: With “Hamilton Authentication Systems” im logged in as Lab Service  

[![image](images/1191_001_b78d7790230c1cfe6606d6e29623b383f0ac04b3.png)

image708×832 11.9 KB](images/1191_001_b78d7790230c1cfe6606d6e29623b383f0ac04b3.png "image")

Regards,  
Manuel

---

## [Reply #24] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-04-05T15:16:28.064Z*

Hi [@Manuel](/u/manuel),

Lab Services should allow you to change the automatic locking setting, but if you have an IVD system then that setting is disabled, see the Help file excerpt below:

![image](images/1191_001_27cd67c6d05f512d37036f9e1549d32731d4d258.png)

You can determine if you have an IVD system by checking the instrument type in System Config Editor in the menu along the left of the window:

![image](images/1191_002_dace4e90bce19a9ccd22eddea1cf5a5abefa4156.png)

Alternatively, you can write a quick method which uses the GetIVDSystem command from the HSLUtilLib, and check the return value:

![image](images/1191_003_8e1d4114e8d0acdc22045689eee71b2cded2f43e.png)

Let me know if you do not have an IVD setup, and I will look into other options.

Thank you,  
Dan

---

## [Reply #25] MBliz (@MBliz)
*Posted: 2024-05-28T18:50:09.512Z*

Hello Nick,  
Is there a way to enable access to the Star+ deck during troubleshooting? If the doors are locked and the door monitoring is enabled, I have no way to fix anything on deck in case of an error. Can an error trigger a custom sub method with the unlocked command?

thanks!

---

## [Reply #27] MBliz (@MBliz)
*Posted: 2024-06-05T21:35:59.727Z*

this is… life changing ![:grinning:](https://labautomation.io/images/emoji/twitter/grinning.png?v=12 ":grinning:") thank you!!

---

## [Reply #28] MBliz (@MBliz)
*Posted: 2024-06-05T22:44:12.628Z*

I spoke too soon.  
I’ve added this to one of my methods and it looks like it defeats the purpose and allows you to completely override the safety requirement of closing the door, upon the first instance of an error. I found that you can troubleshoot, ignore the GUI that pops up, and run with the door open. In fact, if you press “continue” on the GUI with the door open and it will just pop up again, but the method will truck along - you just have a pesky GUI somewhere on the screen.  
Maybe I am using this incorrectly? Any ideas on how to use this and also make sure the door is locked when the method is running as planned?

thank you!

---

## [Reply #29] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-06-06T00:36:58.605Z*

Hi [@MBliz](/u/mbliz)

This was a custom solution for this particular workaround, and I was not aware of this safety vulnerability when I posted. My apologies.

I have deleted the post providing instruction, and the download link has been removed.

Support for this library will no longer be provided.

Thanks.

---
