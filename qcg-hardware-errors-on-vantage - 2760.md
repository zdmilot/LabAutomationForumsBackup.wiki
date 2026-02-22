# QCG Hardware Errors on Vantage

- **Topic URL:** https://labautomation.io/t/qcg-hardware-errors-on-vantage/2760
- **Topic ID:** 2760
- **Total Posts:** 4

---

## [Question #1] John (@Kastronaut)
*Posted: 2024-01-12T17:09:30.148Z*

Hello!

We are looking at optimizing our QCG settings and noticed this error on our Vantage with 2 separate QCGs, and we cleaned the inside chambers that the channels enter into but we still have this issue. The process is as follows:

1. We set up a QCG pickup from our EE as normal, which worked great throughout the day.
2. We then optimized some labware positions for NTR pickup where no crashes occurred, again having no issues.
3. We then experienced this hardware error where the QCG won’t be picked up, and the channels remain in the QCG and the first error message pops up.
4. After hitting “repeat” we then see that channels 3 and 4 think they have tips attached, which causes us to abort the method.

Any ideas?

Initial Error

[![IMG_0537](images/2760_001_bdb9889e3f3dd63abe0c7b68aa3689b165a78594_2_375x500.jpeg)

IMG\_05371920×2560 951 KB](images/2760_001_bdb9889e3f3dd63abe0c7b68aa3689b165a78594_2_375x500.jpeg "IMG_0537")

Error State on Deck

[![IMG_0538](images/2760_002_075d5bb1cbe013ba73e7952e4933bde0349aa4cb_2_375x500.jpeg)

IMG\_05381920×2560 304 KB](images/2760_002_075d5bb1cbe013ba73e7952e4933bde0349aa4cb_2_375x500.jpeg "IMG_0538")

Error State After Hitting “Repeat” and Aborting Method

[![IMG_0539](images/2760_003_2e9ed82db65f426f703035d5271957f69923a4d3_2_375x500.jpeg)

IMG\_05391920×2560 1.11 MB](images/2760_003_2e9ed82db65f426f703035d5271957f69923a4d3_2_375x500.jpeg "IMG_0539")

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-01-12T18:04:02.717Z*

Hi [@Kastronaut](/u/kastronaut),

Can you please upload a copy of the Trace and HxUsbCommTrace file from this run to this [link](https://download.hamiltonsupport.com/wl/?id=nKHUJ7CiSybNQPidMFqoJWCYCeSag1s6). The image you posted doesn’t show the offending error (the Hardware Error on Channel 4). A “Not Executed Error”, seen on Channel 3, occurs when a step doesn’t finish due to a separate error or interruption.

Thank you,  
Dan

---

## [Reply #3] Nadia  (@kalomorich)
*Posted: 2024-01-12T19:19:00.047Z*

Hey Dan, Nadia here. I just uploaded the .trc files from 2 different runs from this morning and the other file as well. Let me know if you need anything else.

---

## [Reply #4] Nadia  (@kalomorich)
*Posted: 2024-01-12T19:26:18.304Z*

The screenshots above are from yesterday where the Hamilton was using channel 4 as the front channel. Today, I restested and used channel 8 as the front channel and was seeing similar error, but not the hardware error. This screenshot is from this morning

[![IMG_5732](images/2760_001_b5bf97a7e2c48b87a680d33b045b91054af3cf6a_2_375x500.jpeg)

IMG\_57321920×2560 575 KB](images/2760_001_b5bf97a7e2c48b87a680d33b045b91054af3cf6a_2_375x500.jpeg "IMG_5732")

---
