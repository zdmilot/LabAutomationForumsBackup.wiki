# Setting TADM mode at runtime

- **Topic URL:** https://labautomation.io/t/setting-tadm-mode-at-runtime/1259
- **Topic ID:** 1259
- **Total Posts:** 7

---

## [Question #1] Benjamin Wohl (@benjaminwohl)
*Posted: 2023-03-22T15:30:56.986Z*

Has anybody figured out a way to set the TADM mode (i.e. Monitoring/Recording) during runtime.  
I tracked down the Hamilton.HxStarConfig.dll, which looking at it with IlSpy seems to be able to do it, but without documentation it is hard to figure out.

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-03-22T15:42:21.270Z*

[@benjaminwohl](/u/benjaminwohl) - Unfortunately this cannot currently be done. The value for TADM monitoring mode is read and applied globally at the onset of the run. Even if you manipulated a way to change it at runtime, the change wouldn’t be regarded until the next run.

Being able to toggle this at runtime is planned for a future release, but I do not have details on timeline at the moment. I can update later on when there is more info.

-Nick

---

## [Reply #3] Benjamin Wohl (@benjaminwohl)
*Posted: 2023-03-22T15:44:31.501Z*

Thank you Nick, at least then I don’t have to waste time on trying it out ![:smiley:](https://labautomation.io/images/emoji/twitter/smiley.png?v=12 ":smiley:")

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-03-22T15:48:06.170Z*

No problem. I am eager for this feature as well!

-Nick

---

## [Reply #5] max (@max)
*Posted: 2025-05-13T11:00:26.153Z*

Hi [@NickHealy\_Hamilton](/u/nickhealy_hamilton).  
I understood that during runtime changing the TADM mode is currently not possible. But is it possible to change the TADM mode off runtime programmatically?  
Regards  
Max

---

## [Reply #6] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-05-13T13:30:22.228Z*

Hi [@max](/u/max) ,

As Nick mentioned earlier, the TADM value for Recording, Monitoring, and Off is read at the beginning of the run during the analysis/connection phase. So even if you programmatically adjusted its value, no changes will be made until the next run.

This being said, you can use the [Liquid Class Library](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FLiquid%20Class%20Library%2FInstall%20LiquidClassLibrary%20V1.1.1.exe&mode=grid&download=1) to programmatically enable or disable TADM on the liquid class level right before use.

[![image](images/1259_001_ac37c041e6c67a677d0a5b4f5bcaa2e04d45707c.png)

image639×398 12.3 KB](images/1259_001_ac37c041e6c67a677d0a5b4f5bcaa2e04d45707c.png "image")

---

## [Reply #7] max (@max)
*Posted: 2025-05-13T19:34:15.779Z*

Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton),  
thank you for your feedback.  
That accounts for changes of the TADM mode while a HSL method is running in the HxRun, right?  
My question was if it is possible to set the TADM mode by means of a software approach before a HSL method is started and without the HxRun running.  
Regards  
Max

---
