# Hamilton CAP error when turning on fans

- **Topic URL:** https://labautomation.io/t/hamilton-cap-error-when-turning-on-fans/4721
- **Topic ID:** 4721
- **Total Posts:** 5

---

## [Question #1] James Horsfall (@jhorsfall)
*Posted: 2024-10-16T23:59:43.502Z*

Hello all!

I recently purchased a secondhand STAR HEPA. Everything appears to be in great condition, but it turns off the fans immediately after starting them. The light works, the environmental reporting works, the only thing that doesn’t work is the reason we bought it… The same behavior happens whether it’s being run through venus or the touchscreen, and there is never any error reported in venus.

Since it’s secondhand, I imagine we’re on our own for actually fixing it, but I was wondering if anyone had any idea what the root cause might be that would cause this immediate shut-down.

[![IMG_3954](images/4721_001_6cefc414aa9ea7fccc23fb5069cc4cb01562bc89_2_375x500.jpeg)

IMG\_39541920×2560 358 KB](images/4721_001_6cefc414aa9ea7fccc23fb5069cc4cb01562bc89_2_375x500.jpeg "IMG_3954")

---

## [Reply #2] Pascal Houtzager (@Pascal)
*Posted: 2024-10-17T07:59:22.574Z*

Would it be possible to showcase a logfile here? Might be just a simple thing.

Also include your Venus version, driver version etc.

---

## [Reply #3] James Horsfall (@jhorsfall)
*Posted: 2024-10-18T16:23:53.188Z*

It’s the 2015 version of the driver version. HSLHamiltonCAP. Venus 4.

Here’s a snippet of the logfile, there doesn’t appear to be anything reporting as wrong. This is the same HEPA control test that we use to run all of our other units, which are the same model.

> 2024-10-16 16:34:24> USER : Trace - complete; EnableHSLControl Called - ComPortNumber - 5.  
> 2024-10-16 16:34:25> USER : Trace - complete; EnableHSLControl Completed - Response Code: 0.  
> 2024-10-16 16:34:25> USER : Trace - complete; SetFanSpeed Called - FanSpeed: 50.  
> 2024-10-16 16:34:25> USER : Trace - complete; SetFanSpeed Completed - Response Code: 0.  
> 2024-10-16 16:34:25> USER : Trace - complete; GetLastErrorMessage Called.  
> 2024-10-16 16:34:25> USER : Trace - complete; GetLastErrorMessage Completed - rLastErrorMessage: “No error.”, Response Code: 0.  
> 2024-10-16 16:34:25> USER : Trace - complete; SetFanState Called - FanState: 1.  
> 2024-10-16 16:34:25> USER : Trace - complete; SetFanState Completed - Response Code: 0.  
> 2024-10-16 16:34:25> USER : Trace - complete; GetLastErrorMessage Called.  
> 2024-10-16 16:34:25> USER : Trace - complete; GetLastErrorMessage Completed - rLastErrorMessage: “No error.”, Response Code: 0.

---

## [Reply #4] Pascal Houtzager (@Pascal)
*Posted: 2024-10-21T07:19:55.620Z*

If you are using Venus 4, I remember that there was a fix needed for Bonaduz systems. I am not allowed to share any files, so I am tagging [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) or [@NickHealy\_Hamilton](/u/nickhealy_hamilton)

How have you added your device? Did you add it also on the deck too as a system? It’s been a few years since I installed a HEPA, but I remember that I had to add it to the system deck and then use it as a device. But only after installing this extra driver for bonaduz.

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-10-21T17:55:37.639Z*

This is the newer style, Clean Air Protection or CAP. The older style HEPA hood was added as a device.

As for the specific issue with this CAP, it might be drawing too much amperage and is shutting down. The recommendation is to have a Hamilton service visit, but I understand that this was bought secondhand so the support options may be limited. You can reach out to the service hotline to determine what may be possible though!

---
