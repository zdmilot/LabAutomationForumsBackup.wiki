# Report generation at end of method run

- **Topic URL:** https://labautomation.io/t/report-generation-at-end-of-method-run/5907
- **Topic ID:** 5907
- **Total Posts:** 27

---

## [Question #1] Sushil (@Sushil)
*Posted: 2025-04-21T16:18:24.168Z*

Hello!

I am wondering if any Hamilton users here have been able to create custom reports that are generated at the end of the method run. Ideally looking for a .txt file or PDF file output that would display select variables that I’m tracing throughout the method.

Any examples of commands used to generate these reports would be much appreciated! Thank you!

---

## [Reply #2] Jordan (@desert_platypus)
*Posted: 2025-04-25T20:38:16.769Z*

Relatively new programmer here but this can be done through the ‘File: Open’ single step, and looping over the variables you want to write with the ‘File: Write’ command. Here is an example I just worked on today to generate a barcode export report containing destination barcodes and well locations as a .csv.

[![image](images/5907_001_f42026fc82d16b32aa10bc6316472fded2a4b9ae_2_690x314.png)

image1082×493 41.8 KB](images/5907_001_f42026fc82d16b32aa10bc6316472fded2a4b9ae_2_690x314.png "image")

---

## [Reply #3] bowlineknot (@bowlineknot)
*Posted: 2025-04-28T20:30:52.836Z*

If you take the Venus II course from Hamilton they go over it.

To add, you can add information to an array as your method runs, such as timing, and when certain actions are taken and then at the end of method write the array to a txt or even csv file as the other poster mentioned.

---

## [Reply #4] Mike (@mwm)
*Posted: 2025-04-29T11:54:05.753Z*

If you’re in method editor and go to “Help” and then “Help Topics”. You can search for file and will find all of the file commands in HSL. Venus supports .xls, .txt, .csv, .tab, & .asc files. It’s good to read this information to fully understand the capability however, there are also the file handling commands as shown above by Desert\_platypus under general steps that are simpler to use.  

[![Venus File](images/5907_001_4019e159ca192a449ebadb582e18e517b630163c_2_690x371.jpeg)

Venus File2524×1359 374 KB](images/5907_001_4019e159ca192a449ebadb582e18e517b630163c_2_690x371.jpeg "Venus File")

---

## [Reply #5] Sushil (@Sushil)
*Posted: 2025-04-30T15:56:07.655Z*

Thank you all for the helpful information! I was able to use the File Handling commands to update a .xls with my variable information, which now gets written to every time that method is run and records the relevant details.

I guess what I am more interested in would be a PDF report generation, similar to the one that appears at the conclusion of the Daily Maintenance method. Is there a way to copy/modify the maintenance method to create a report specific to my variable information?

The idea is to have a document that could be attached in a lab notebook entry, which only shows variable information specific to the run that was just completed. Currently my .xls solution shows information from all runs of the same method, as the file just gets updated with a new row each time

---

## [Reply #6] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-04-30T17:45:34.874Z*

Hi [@Sushil](/u/sushil),

There is a new library that was recently released (yesterday) exactly for this purpose. The Hamilton PDF Report Generator can be downloaded at this [link](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FHamilton%20PDF%20Report%20Generator%20v1.0.exe&mode=grid), and can be found in the Library Downloads section for future reference.

A list of available functions can be found below. In general, the process consists of creating a New Report, adding desired text/objects (Header/Footer, Images, Tables, Text), then Save Report.

[![{C01D1B64-929E-45DA-BCC1-E24E2C769EDC}](images/5907_001_1a32ff95b01851e6407767f1ac2b97a11ea4d8dc.png)

{C01D1B64-929E-45DA-BCC1-E24E2C769EDC}346×237 2.85 KB](images/5907_001_1a32ff95b01851e6407767f1ac2b97a11ea4d8dc.png "{C01D1B64-929E-45DA-BCC1-E24E2C769EDC}")

It can take some time to get used to the flow of commands, and several of them are a bit bulky in terms of parameters, but along with the library there is a demo method which gets installed to the “C:\Program Files (x86)\Hamilton\Methods\Library Demo Methods” folder called “Hamilton PDF Report Generator Demo.med”. I highly suggest running this demo method before trying to work with the library as it helps give an idea of what the library can do and how to do it. Of course, also refer to the help file while programming your own report.

The demo method has two major paths: ‘generate a demo VeriPlate report’ and ‘generate a custom report’. I suggest running the former option first to give an example of what the library is capable of, then run the latter option to receive a dialog-by-dialog walkthrough of making your own report. Afterwards, refer to the code in the demo method to get a sense of how to write it into your own method (I find the VeriPlate sub-method most cleanly outlines what this looks like).

Again, I will note that this library is very new, so use cases up to this point are limited. If you run into any issues, please follow up here and we will do our best to support.

Thank you,  
Dan

---

## [Reply #7] Sushil (@Sushil)
*Posted: 2025-05-01T12:51:24.304Z*

Thank you for sharing Dan, this is fantastic! I’ll play around with the library and respond with any issues/feedback. Much appreciated!

---

## [Reply #8] Pascal Houtzager (@Pascal)
*Posted: 2025-05-05T06:49:19.700Z*

Depends what you wish to do, personally I am a fan of a .csv to be generated, not all PC’s in our company have Excel installed and some users are running on other OS-es so text-based is the way to go for us.

One of the things I simply create is a string and at the end of the method I simply generate a report

[![image](images/5907_001_801c3f63a11f069f52f73cb37a5508404658bbdb.png)

image769×275 24.4 KB](images/5907_001_801c3f63a11f069f52f73cb37a5508404658bbdb.png "image")

Followed by

[![image](images/5907_002_ba3627d060846338e35f5e3909174db20be7aaea.png)

image877×373 30.1 KB](images/5907_002_ba3627d060846338e35f5e3909174db20be7aaea.png "image")

Simply…lovely

---

## [Reply #9] Mike (@mwm)
*Posted: 2025-05-06T16:58:12.839Z*

Excited to take a look at this library. I created an account to view the library and am waiting for a moderator to approve my account.

---

## [Reply #10] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-05-06T17:02:54.051Z*

Apologies everyone, the previous link in my initial post regarding the Hamilton PDF Report Generator Library was incorrect. I’ve updated the link to the download (it should not require an account) and re-linked here as well: [Hamilton PDF Report Generator v1.0.exe :: Hamilton](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FHamilton%20PDF%20Report%20Generator%20v1.0.exe&mode=grid)

Thank you,  
Dan

---

## [Reply #11] Gareth Price (@Gareth)
*Posted: 2025-05-12T12:16:47.866Z*

Hey Dan,  
This looks great thank you.  
The demo method crashes Venus 4 - does that mean its Venus 6 only?

---

## [Reply #12] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-05-12T14:00:16.160Z*

Hi [@Gareth](/u/gareth),

Both the library and demo method have been tested on VENUS 4 and confirmed to work. Does the method crash Method Editor or Run Control?

Thank you,  
Dan

---

## [Reply #13] Christina (@Christina)
*Posted: 2025-05-13T13:29:52.557Z*

Just posting a message here to let you know that this was very helpful, I was able to create a custom report from your explanation. Thanks!

---

## [Reply #14] Pascal Houtzager (@Pascal)
*Posted: 2025-05-14T08:39:33.317Z*

Lovely! Thanks for letting me know ![:smiley:](https://labautomation.io/images/emoji/twitter/smiley.png?v=13 ":smiley:")

---

## [Reply #15] Xianghua (@Xianghua)
*Posted: 2025-05-16T16:33:37.994Z*

Lovely to see the different approaches to generate reports!  
In my case, I have developed a C# program to handle report generation. Because the input worklist can be quite complex, the program also parses and analyzes the corresponding trace log files, comparing them against the original worklist. This enables automated and immediate verification of each instrument run, ensuring that execution matches expectations with minimal manual intervention.

---

## [Reply #17] Tilen (@Tilen)
*Posted: 2025-06-18T12:07:34.318Z*

Hi everyone,

I’m currently working with the **Hamilton PDF Report Generator**, and I’m encountering an error when trying to execute the **Demo** method. The issue seems to be related to missing the *Hamilton Tools* library.

Here are some of the errors:

```
Hamilton PDF Report Generator.hsl(14) : error 1312: cannot open include file: '..\Hamilton Tools\Hamilton Tools.hsl'
error 1302: 'Hamilton_Tools::Check::String' undeclared identifier
error 1302: 'Hamilton_Tools::Trace::Action::Start' undeclared identifier
error 1302: 'Hamilton_Tools::String::ToString' undeclared identifier
```

I reached out to Hamilton support and they provided me with the **LiquidClassLibrary**, but unfortunately, that did not resolve the issue.

Has anyone else faced this issue?

---

## [Reply #18] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-06-18T13:15:29.520Z*

Hi Tilen,

My mistake - I sent you the wrong Tools library. Here’s [the link](https://download.hamiltonsupport.com/wl/?id=Iy7U8ZisVfoV22oZdTiMfRDidBLSVhYF) to what you need.

Thank you,

Eric

---

## [Reply #19] Tilen (@Tilen)
*Posted: 2025-06-30T06:46:56.071Z*

Hi, we managed to get PDF reporting to work on our personal computers.

However, we’ve run into issues during installation on a computer in the lab, which does not have access to the internet. During the installation of the “Hamilton PDF Report Generator” library, the installation of “Hamilton ASWStandard” is also required. We had installed ASWStandard manually. However, when we tried again to install the PDF Report Generator, the following message was displayed: “Your system requires Hamilton ASWStandard,” and the installation was aborted.

[![image](images/5907_001_120891bbb04c5b862adadba32c5b2eef16cc7140.png)

image461×248 20.5 KB](images/5907_001_120891bbb04c5b862adadba32c5b2eef16cc7140.png "image")

---

## [Reply #20] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-06-30T14:31:35.168Z*

Hi [@Tilen](/u/tilen) ,

Can you take a screenshot of your ASW Global that is currently installed? See below for an example:

[![image](images/5907_001_37d7bbc36d82406132354f4616991c1e0e5677d5.png)

image528×267 7.71 KB](images/5907_001_37d7bbc36d82406132354f4616991c1e0e5677d5.png "image")

It’s possible you have an older version installed.

---

## [Reply #21] Tilen (@Tilen)
*Posted: 2025-07-01T06:27:50.894Z*

[![slika (1)](images/5907_001_8acb34a1495c6b3778b93dc3347b97c6fa856c7e_2_689x499.png)

slika (1)764×554 28.8 KB](images/5907_001_8acb34a1495c6b3778b93dc3347b97c6fa856c7e_2_689x499.png "slika (1)")

[![image](images/5907_002_6fb2d962c974f53f4637e20d7e2db1e8b6694fa8.png)

image506×395 9.77 KB](images/5907_002_6fb2d962c974f53f4637e20d7e2db1e8b6694fa8.png "image")

---

## [Reply #22] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-07-01T20:10:19.753Z*

Hi [@Tilen](/u/tilen),

The ASWStandard Library is made up of two separate libraries, the ASWGlobal and TraceLevel library. To get past the ASWStandard check, both secondary libraries need to listed in the Programs list, and both libraries need to have their subfolders/files present in the “C:\Program Files (x86)\Hamilton\Library\ASWStandard” folder:

[![image](images/5907_001_83b2efaf01844a7307ab0e6b982c8a6e9fd1b8d3.png)

image239×122 3.04 KB](images/5907_001_83b2efaf01844a7307ab0e6b982c8a6e9fd1b8d3.png "image")

My suggestion would be to uninstall the ASWGlobal and TraceLevel libraries from the Programs List, delete the “C:\Program Files (x86)\Hamilton\Library\ASWStandard” folder, then reinstall the ASWStandard library. This will make sure all of the correct folders/files are present.

Thank you,  
Dan

---

## [Reply #23] Tilen (@Tilen)
*Posted: 2025-07-11T10:05:30.052Z*

Hi,

We had an ASWStandard folder in the Hamilton\_old folder, which came from a previous version of Venus.  
After deleting it, everything works.

Thank you

---

## [Reply #24] Tilen (@Tilen)
*Posted: 2025-07-11T10:09:56.846Z*

Why does the Hamilton PDF Report Generator library need access to the “Hamilton PDF Report Generator.log” file?

We need the “Logfiles” folder to be set to write-once, and therefore, the library cannot have continuous access to the “Hamilton PDF Report Generator.log” file.

---

## [Reply #25] Pascal Houtzager (@Pascal)
*Posted: 2025-07-11T11:59:35.689Z*

I just tested with a method in my VM, but as far as I see it only needs access when it is called upon. Just like your regular logfile would have. How do you work with a method and only have the folder to be write-once?

Out of curiosity, what requirement needs this? Is this a local requirement or a IVD requirement? I am developing methods with IVD in mind, so it would be nice to prep for this if needed.

---

## [Reply #26] Tilen (@Tilen)
*Posted: 2025-07-11T12:23:58.158Z*

All the files in this folder are write-once, and a new regular log file is generated every time the method is executed. On the other hand, the PDF generator library appends logs to an existing log file.

We need this setup for GMP, and we want to avoid the possibility of modifying regular Trace files.

The log for the PDF report generator is not really needed, but it prevents the method from finishing.

---

## [Reply #27] Sushil (@Sushil)
*Posted: 2025-10-31T14:16:42.843Z*

Hi Dan, wanted to revive this topic with a question on returning error messages as strings in order to trace them into the PDF report generator.

We currently have the PDF report enabled in our analytical methods to display user and method information such as who’s logged in, what assay conditions are being performed, how many samples, etc. I’d like to have an “OnAbort” version of the report which gets generated if the method errors out, and have the last error message (causing the abort) to be traced into the PDF somehow. Any guidance on what the best approach for this would be?

Thanks!

---

## [Reply #28] Patrick (@PatrickM)
*Posted: 2025-10-31T14:49:20.088Z*

You can extract that information from the trace file. There is another topic on here that tells you how to build the name of the specific trace file of th currently active method. Then you can open the file by extracting each row as string and checking whether the sub string “Method has been aborted” is contained therein. The line above that will contain the error that led to the abort.

My recommendation would be to open the .trc as ASCII, set the position to the last row (File: Set Position), get that number and then loop over it, searching each row for the sub-string and counting down by one after each loop, until you get a hit for the sub-string, then loop break. After that reduce the row number by 1 once more and you got the string of interest.

---
