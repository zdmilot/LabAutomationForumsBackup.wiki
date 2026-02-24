# Corrupted Venus 6 Install? (Fixed)

- **Topic URL:** https://labautomation.io/t/corrupted-venus-6-install-fixed/4665
- **Topic ID:** 4665
- **Total Posts:** 1

---

## [Question #1] Stefan Golas (@Stefan)
*Posted: 2024-10-08T19:54:48.617Z*

I think there was some user activity that seems to have corrupted my Venus 6 install. I am seeing errors that I’ve never seen before when I try to run a method.

I thought I had a Venus 6 installer on a USB but there’s not a single executable that’s obviously the one that will repair Venus the way I’m familiar with on older versions. Is there any chance I could get a copy of Venus 6 from Hamilton? I won’t share it publicly if that would be preferred. If what I’m seeing could be fixed some other way that would be helpful.

I think the source is that someone moved a log file from the LogFiles folder. Could that really have caused what I’m seeing?

![hamiltonerror](images/4665_001_06629c987c510a0bc4c7f6a39b711573f55ea74e.png)  
![hamiltonerror2](images/4665_002_4ab0e6632d6286b34f0e4e6f5fe7186737ad49e9.png)

Solution: Permissions got changed on the LogFiles folder due to erroneous copying of files. User permissions should be set to full access.

---
