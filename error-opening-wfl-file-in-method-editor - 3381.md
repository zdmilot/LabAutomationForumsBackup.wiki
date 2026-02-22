# Error opening .wfl file in method editor

- **Topic URL:** https://labautomation.io/t/error-opening-wfl-file-in-method-editor/3381
- **Topic ID:** 3381
- **Total Posts:** 8

---

## [Question #1] Emily Phillips (@ephillips)
*Posted: 2024-04-05T21:28:17.280Z*

Hi all. Wondering if anyone has ever seen this before when trying to open a .wfl file in method editor:

![image](images/3381_001_0ceb4ac71eec9757e63124fae1b6be0c940700af.png)

(Hamilton Method Editor window says: Failed to find the sub-method main. The current action is cancelled)

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-04-08T15:46:37.906Z*

Hi [@ephillips](/u/ephillips),

This error can occur when trying to open a workflow on a VENUS install that doesn’t have Dynamic Scheduler installed. If you can confirm that the computer you are trying to open the workflow on does have Dynamic Scheduler installed, then please upload a package file of the workflow to this [link](https://download.hamiltonsupport.com/wl/?id=tyyahF03JSQA8KGj5Oc39m7IObdo5yJ2) and I will take a look at other potential causes.

Thank you,  
Dan

---

## [Reply #3] Emily Phillips (@ephillips)
*Posted: 2024-04-10T18:13:41.207Z*

Hey Dan,

Thank you for this information. Unfortunately I cannot share the package file of the method. How would I determine if I have dynamic scheduler installed?

Thanks!  
-Emily

---

## [Reply #4] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-04-10T19:22:05.129Z*

Hi [@ephillips](/u/ephillips),

Can you confirm for me the version of VENUS you have installed on your computer? With that, I can help determine your scheduler installation.

Thank you,  
Dan

---

## [Reply #5] Emily Phillips (@ephillips)
*Posted: 2024-04-10T19:39:52.088Z*

Yes! I have Venus 4.

Thanks,  
Emily

---

## [Reply #6] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-04-10T19:49:27.497Z*

Hi [@ephillips](/u/ephillips),

From the Windows Start Menu, search for “programs” to bring up the “Add or remove programs” window (this can also be found through the Windows Control Panel under Programs > Uninstall a program):  
![image](images/3381_001_9f87d4599e9a0da181596255fd16c3007aeed03c.png)

In the window that pops up, search for “schedule”. If the “Hamilton VENUS Dynamic Scheduler” shows in the list, then it is installed on your computer:

![image](images/3381_002_358f2855fa60af2794182c980622ca4a5fe0381a.png)

Thank you,  
Dan

---

## [Reply #7] Emily Phillips (@ephillips)
*Posted: 2024-04-10T20:44:41.550Z*

Hey Dan,

It appears that I do have Hamilton VENUS Dynamic Scheduler installed. Do you know where this application is located within the HAMILTON folder? I am wondering if there is a permissions issue caused by a company-wide windows update since none of our development team members are able to open a .wfl file currently.

---

## [Reply #8] Emily Phillips (@ephillips)
*Posted: 2024-04-10T21:06:24.760Z*

As additional information, when attempting to run in run control this error is received: error 2000: no scheduler : Additional feature ‘HSL Scheduler’ is a corrupt installation and is invalid.

---
