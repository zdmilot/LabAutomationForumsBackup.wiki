# Check sum verification failed - Unable to Open Method Editor or Use Run Control

- **Topic URL:** https://labautomation.io/t/check-sum-verification-failed-unable-to-open-method-editor-or-use-run-control/4623
- **Topic ID:** 4623
- **Total Posts:** 4

---

## [Question #1] partyparrot (@partyparrot)
*Posted: 2024-10-03T13:07:13.628Z*

Hey all,

Recently one of our systems has randomly experienced a check sum verification failure that caused Method Editor to not open and we are also unable to run any methods through Run Control. The error is shown below.

![checksum_error_09032024](images/4623_001_946667c6b36816810ad08a925039be5288cfc73a.png)

Has anyone run into this issue before? We have disabled check sum verification in the system configuration settings for now to get around this, but have never seen this issue before. Wondering if others have also seen this issue and how they went about solving the issue. This issue seemed to have happened after we upgraded our software to VoV v2.2.

Thanks!

---

## [Reply #2] Kalpesh Gupta (@Kalpesh)
*Posted: 2024-10-04T01:31:06.651Z*

we always have checksum disables but in past i saw this when multiple users changed the method and 1 person had checksum disable and other one have it enable

---

## [Reply #3] Sorro (@Sorro)
*Posted: 2024-10-04T06:05:31.307Z*

I have seen this problem when many larger image files were embedded directly in dialogs. If I remember correctly, these were well over 10 MB in total. The problem was then solved by linking via variables.

---

## [Reply #4] Christina (@Christina)
*Posted: 2024-12-03T17:10:13.151Z*

I just wanted to say that this recently happened to me. I came here looking for an answer and luckily I found your explanation. I had added quite a few images to the dialogs that were over the recommended 100kb.

---
