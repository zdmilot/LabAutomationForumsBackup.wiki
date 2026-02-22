# Hepa Hood Error

- **Topic URL:** https://labautomation.io/t/hepa-hood-error/1379
- **Topic ID:** 1379
- **Total Posts:** 8

---

## [Question #1] Bailey Randolph (@randob)
*Posted: 2023-04-12T15:39:21.286Z*

Hello,

We are receiving this error message in regards to our HEPA hood: Instrumennt Error: Couldn’t setup the fan controller communications. Error Code: 0x52 - 0x1 - 0x8001 when we try to run one of our methods. We have tried to go into the Device Manager, on the computer and change the advanced settings in the specified com port, because we know that the Com Port for the hood should be mapped to the “Isolated RS-485 Port”. When we are in the advanced settings we have the RS-485 option but it also has a drop down menu containing 4 other options: Full DUPLEX, Full DUPLEX TXEN AO, Half Duplex, and Half Duplex Echo. I have gone through all four of those options with the RS-485 setting and still we are running into the same error message.

We did ensure that the HEPA hood is plugged in, and is turned on, and we can hear the click of the hood when we flip the power switch… Any thoughts?

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-04-12T17:09:26.109Z*

Have there been any updates to the computer recently?

My recommendation is to unplug the HEPA USB, restart the computer, plug it in again, and check the Device Manager to confirm the RS-485 port is present and there is an assigned COM. If it all looks good there (as shown below) and you are still seeing an issue, I recommend reaching out to your local support to further troubleshoot.

[![image](images/1379_001_bfd7f695d199ffd5411dc164c248876a5a37e393_2_690x498.png)

image793×573 55.5 KB](images/1379_001_bfd7f695d199ffd5411dc164c248876a5a37e393_2_690x498.png "image")

---

## [Reply #3] Bailey Randolph (@randob)
*Posted: 2023-04-12T18:14:00.667Z*

Thank you for the response, yes there were some updates to the computer when the PM was done, which caused for some of our configurations to be off, so we had an application specialist come in and fix the errors that we had from that. So unfortunately I am assuming that this also had some effect on the com ports. I tried following the unplugging, restart and plugging back in and that did not change any of the com ports.

We have also gone ahead and have reached out to our FAS as well as posting here.

---

## [Reply #4] Bailey Randolph (@randob)
*Posted: 2023-04-14T12:33:40.797Z*

Just to follow up on this thread. My teammate and I were able to fix this issue!

When looking back at the device manager we noticed that there was an unknown device that would pop up above the ports list. To confirm our hunch we un-plugged and plugged back in the Hepa Hood USB, which would cause that unknown device to disappear and reappear. After that we went ahead and uninstalled the HEPA library and the USB driver. Then went ahead and reinstalled both, restarted the computer and went back into the device manager to see that the correct RS-485 Isolated Port was now in our ports list.

To confirm that the HEPA hood was working, we went ahead and opened our script, changed the port number to the specified one in the ports list and ran the script. The fan successfully connected and turned on!

---

## [Reply #5] Lucas Cespedes (@AutomationSENAI)
*Posted: 2023-05-18T19:32:52.701Z*

My device manager seems to have issue with the Port of HEPA filter. It is not shown as RS-485, instead is displayed “Model USOPTL4”. I have tried to install different driver versions, but none have worked. Also, in the method editor software I have encountered another error in printscreen below.  

[![HEPA 5 - depois do driver Renan](images/1379_001_dbefebbc810dadadd8740c9114e37edabe6177c2_2_690x388.jpeg)

HEPA 5 - depois do driver Renan1920×1080 327 KB](images/1379_001_dbefebbc810dadadd8740c9114e37edabe6177c2_2_690x388.jpeg "HEPA 5 - depois do driver Renan")

---

## [Reply #6] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-05-18T20:17:38.926Z*

Which version of VENUS are you running? I assume this is Windows10?

I suspect you are using an out of date/incompatible driver. Check the [materials share](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Device%20Libraries%2FHamilton%20Hx%20Fan%20v1.0%20%286603874-01%29.zip&mode=grid) for the most recent version of the HEPA fan driver. This will install a device HSL library, and does not connect as a deck device that you add as an instrument to a deck layout. This was modified as the older-style deck-instrument driver is not compatible with Windows 10.

You will want to uninstall any previous HEPA drivers you installed in previous attempts.

The linked driver will also install with it the required USB driver for PC connection and communication, which should resolve the issue the device manager issue.

-Nick

---

## [Reply #7] Lucas Cespedes (@AutomationSENAI)
*Posted: 2023-05-19T12:51:00.674Z*

Thank you Nick! I am using Windows 11 Pro and it worked with this latest version (Hamilton Hx Fan v1.0 (6603874-01). Is there any tutorials or demo methods on how to use the HEPA library?

Best,

---

## [Reply #8] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-05-19T17:39:35.662Z*

Here’s a [Hepa test method](https://download.hamiltonsupport.com/wl/?id=7bcPIMTfAmgcVn0DaiPJ8HStp4C6dgzO) I drafted a while back. Hope it helps!

FYI, VENUS four is only validated for use with Windows 10. Glad you have it working on 11, but know that we can’t guarantee performance - we’ve seen it work on some setups and not on others. The next version of VENUS will be Windows 10 and 11 compatible.

---
