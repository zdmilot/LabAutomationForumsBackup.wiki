# Get Firmware Versions

- **Topic URL:** https://labautomation.io/t/get-firmware-versions/5964
- **Topic ID:** 5964
- **Total Posts:** 10

---

## [Question #1] Matt Spaziani (@spazianim)
*Posted: 2025-04-30T14:56:56.286Z*

Hey all! My lab wants a CSV file to be output from each method that has the firmware versions of the instrument, along with other information. I recognize that the firmware versions are output in the Trace file, but I want to see if there is a way to get the firmware versions in-method and then automatically log them to a CSV. Does anyone have any suggestions?

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-04-30T17:54:28.445Z*

Hi [@spazianim](/u/spazianim),

I wrote a code snippet below that is a fairly simple way of extracting the firmware versions directly from the Trace file:

[![{8B61D10C-F11A-4087-AA83-3DCC78691703}](images/5964_001_a9819e8d55e3129635436edd120339651f2985bb.png)

{8B61D10C-F11A-4087-AA83-3DCC78691703}599×477 33 KB](images/5964_001_a9819e8d55e3129635436edd120339651f2985bb.png "{8B61D10C-F11A-4087-AA83-3DCC78691703}")

Outlined:

1. Use the default library HSLUtilLib’s ‘GetUniqueRunId’ function to get the Run GUID which is generated as part of the Trace file name. Concatenate this with the LogFiles directory, method name, and suffix/extension to generate the current run’s Trace File Path.
2. Use a File: Open command to open the Trace file as an “ASCII File”, loop over said file and check if the given line contains the substring “Firmware version”. If so, add to an array.

The method and trace will pick up from this point and continue normally.

Thank you,  
Dan

---

## [Reply #3] Pascal Houtzager (@Pascal)
*Posted: 2025-05-01T05:51:49.689Z*

Hi [@spazianim](/u/spazianim)

If you like to use firmware commands, I can hook you up with a few commands

Basically you can use one command to retrieve the modules (C0, r0, i0, p1, p2 etc) and then query each module with command RF to retrieve this value.

I use it for the same purpose. Full tracing into a csv file. Happy to share with you.

---

## [Reply #4] Matt Spaziani (@spazianim)
*Posted: 2025-05-01T12:52:12.597Z*

Hey Pascal! That sounds great! Could you please send it my way? If you have any additional firmware command documentation, I’d love that too!

---

## [Reply #5] Pascal Houtzager (@Pascal)
*Posted: 2025-05-02T06:58:45.629Z*

Excellent! I have created a package for you.

I’ll just tag [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) here if he has some space to share this with because it’s quite a handy thing.

---

## [Reply #6] Matt Spaziani (@spazianim)
*Posted: 2025-05-02T12:26:58.940Z*

Thank you so much! I really appreciate you creating a package for me. Please let me know if you need my email address or anything to send it my way.

---

## [Reply #7] Pascal Houtzager (@Pascal)
*Posted: 2025-05-03T08:01:10.734Z*

Hi [@spazianim](/u/spazianim)

Created the package for you (and others). Uploaded it to the drive that I got from Eric, should be in the repo soon.

pH

---

## [Reply #8] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-05-03T14:19:09.929Z*

Uploaded to the Methods folder [here](https://download.hamiltonsupport.com/wl/?id=q3f4oquKRio8pQBPefoMSpDeXOIYesfC). It looks like the export is a hampackage which would require VENUS 6 or above to import, fyi.

---

## [Reply #9] Matt Spaziani (@spazianim)
*Posted: 2025-05-05T17:13:10.703Z*

[@Pascal](/u/pascal) [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) Thank you both so much. Unfortunately, I only have access to VENUS 4 and am unable to import this package. Is there a VENUS 4 package you could provide? If not, is there any documentation you could send my way that has the firmware commands on it or something similar?

---

## [Reply #10] Lukas Bromig (@lukas.bromig)
*Posted: 2025-05-07T06:58:53.776Z*

Hi Pascal,  
with our SDK you can just call the get\_firmware command. Obviously that would cut out Venus entirely, but I can tell you, writing methods for the ML STAR with Python is so much faster!  

[![Screenshot 2025-05-07 at 08.57.41](images/5964_001_d5bc1b2a11adc5b773893ab7aaf6b06d898301c9_2_690x344.png)

Screenshot 2025-05-07 at 08.57.412790×1394 468 KB](images/5964_001_d5bc1b2a11adc5b773893ab7aaf6b06d898301c9_2_690x344.png "Screenshot 2025-05-07 at 08.57.41")

---
