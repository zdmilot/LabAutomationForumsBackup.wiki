# Error starting Venus 6

- **Topic URL:** https://labautomation.io/t/error-starting-venus-6/4063
- **Topic ID:** 4063
- **Total Posts:** 13

---

## [Question #1] Thomas  (@tbever)
*Posted: 2024-07-12T17:52:41.113Z*

I am consistently getting two errors when I start Venus: An instrument error and a communication error with the Venus WebAPI Host. I’ve found a resolution, which is to just blanket restart all of the Hamilton services (Web Client, Web Server, and WebAPI Host) and then restarting Venus 6.

This is more of a nuisance problem than anything else at the moment. I’m not sure if this situation is stemming from something with our IT or Hamilton’s software. I’m generally curious to know if anyone else has experienced this before I submit a ticket to either group.

[![Hamilton_webapi_error](images/4063_001_f38f0446b8542a4180612de68c50468b89dfd7e3_2_666x500.jpeg)

Hamilton\_webapi\_error1920×1440 136 KB](images/4063_001_f38f0446b8542a4180612de68c50468b89dfd7e3_2_666x500.jpeg "Hamilton_webapi_error")

[![venus_localhost_error](images/4063_002_6f07135215dd40dbb71edeca5a68c5881020f613_2_666x500.jpeg)

venus\_localhost\_error1920×1440 104 KB](images/4063_002_6f07135215dd40dbb71edeca5a68c5881020f613_2_666x500.jpeg "venus_localhost_error")

---

## [Reply #2] Robert Keyser (@RKeyser)
*Posted: 2025-07-23T22:58:46.967Z*

Did you figure out what was causing this? I can’t seem to start Venus either and am getting the same errors. However, your fix isn’t working for me - I tried restarting all of the Hamilton services and still can’t open Venus. I also can’t get to the swagger docs, and nothing shows up in the event logs.

---

## [Reply #3] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-07-24T12:59:09.227Z*

Hi [@RKeyser](/u/rkeyser) ,

I’m sorry to hear you are having issues starting the software. Can you confirm which version of VENUS you have installed? Has it never started since installation? Or is this a new occurrence?

Sometimes the SQL Server fails to start which can block the UI from loading. Confirm in Computer Management that the SQL Server (HAMILTON) is currently running. If it is not, then right click it and choose Start.

[![image](images/4063_001_cb158e85a93a0d14cf5793227553af44c43b0b01_2_689x363.png)

image1344×708 42 KB](images/4063_001_cb158e85a93a0d14cf5793227553af44c43b0b01_2_689x363.png "image")

Also confirm that all 4 of the VENUS services are currently running. If any are stopped, right click them to start again.

[![image](images/4063_002_722b2e0a4fad19a6ed80f677b250511438e588bf.png)

image864×218 14.6 KB](images/4063_002_722b2e0a4fad19a6ed80f677b250511438e588bf.png "image")

---

## [Reply #4] Robert Keyser (@RKeyser)
*Posted: 2025-07-24T14:02:07.539Z*

Thanks a lot Brandon - I’m not in the lab today, but I will try these when I get back and let you know. Much appreciated.

---

## [Reply #5] Thomas  (@tbever)
*Posted: 2025-07-24T14:16:53.484Z*

I did not ever find the root cause (or resolution) for this issue. I actually haven’t even touched our Starlet since I originally made the post. I would be curious to know if the suggestion that Brandon made works for you. Good luck!

---

## [Reply #6] Robert Keyser (@RKeyser)
*Posted: 2025-07-28T15:49:44.317Z*

SQL Server is running.

I only have 3 Hamilton Services running (Web Server, Web Client Services, and WebAPI Host) - looks like the identity provider one is missing. I also get an error when starting up the System Configuration Editor…

“The file “users.cfg” is not signed for this system”

[@BrandonBare\_Hamilton](/u/brandonbare_hamilton), do you know how I can install the identity provider? Thanks again for your help.

We’ve just been running this system through Method Editor - so I’m not sure if the Venus UI was ever loading properly.

- Rob

---

## [Reply #7] Alexander Baza (@Abaza)
*Posted: 2025-07-28T16:55:31.390Z*

Hey there [@RKeyser](/u/rkeyser)  
This happened to me on all our instruments after updating to Venus 6. The only remedy to this was going into Windows services and manually restarting the WebAPIHost service. Are you on 6.0.2 or 6.2.1?  
In the windows services you can try to have set to automatically restarting and also tell it to retry upon failure. Sometimes that helped. Otherwise I had to remote in to each system every morning and start the service before ops started processing samples for the day

---

## [Reply #8] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-07-28T21:20:20.935Z*

Hi [@RKeyser](/u/rkeyser) ,

Apologies for the confusion. I have a test version of the next VENUS build installed on my computer. You should only have the 3 services that you listed. The fact that your users.cfg file is throwing an error suggests the installation was not complete in some way or another. You should be able to delete the users.cfg file (back it up just in case) and it should automatically recreate it when you attempt to open system configuration editor.

[![image](images/4063_001_378cd9aad455ff0198196d42fb2fe2111cf832e0.png)

image796×186 7.18 KB](images/4063_001_378cd9aad455ff0198196d42fb2fe2111cf832e0.png "image")

This can become corrupted if an OS change has occurred (Win10 → Win11). If this is the case, deleting the file and it being created should correct that.

Would you be able to upload the installation logs to the link below:

![](images/4063_002_7a001b4c2d7272ed7ed81d03ccfaefa3d8a92e90.png)
[download.hamiltonsupport.com](https://download.hamiltonsupport.com/wl/?id=9qTkzRVGKVu4I0dzTYi6ZuPwV2lL8XTR)

### [Hamilton :: The requested file requires a password.](https://download.hamiltonsupport.com/wl/?id=9qTkzRVGKVu4I0dzTYi6ZuPwV2lL8XTR)

Password: Hamilton2025

They are located in your local temp folder. This can be accessed by typing %temp% in your file explorer. The logs should look like this:

[![image](images/4063_003_77a67c960233091f749ee9e24969db096f6b7b65.png)

image414×178 2.12 KB](images/4063_003_77a67c960233091f749ee9e24969db096f6b7b65.png "image")

---

## [Reply #9] Robert Keyser (@RKeyser)
*Posted: 2025-07-28T23:13:48.581Z*

Thanks again Brandon. The user.cfg file was re-created and there is no longer an error message when opening the System Configuration Editor.

I didn’t have any of the install files in the temp folder. I clicked around a bit and didn’t see them in any of the other PC user folders or anywhere else. This system was installed in Sept / Oct of 2024. Anywhere else I could look?

Thanks again for the help.

---

## [Reply #10] Robert Keyser (@RKeyser)
*Posted: 2025-07-28T23:14:50.910Z*

Thanks [@Abaza](/u/abaza) - I’ve tried restarting the service (and all of the other Hamilton services), but it hasn’t resolved the issue.

---

## [Reply #11] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-07-29T18:45:59.740Z*

Hi [@RKeyser](/u/rkeyser) ,

Ah ok then the installation logs would be long gone. So, is this a recent issue? Has any windows related updates happened?

I would recommend having a local FAS come in to lay eyes on the computer. Send me a DM with your serial number and I’ll help you get in touch with your local FAS.

---

## [Reply #12] Robert Keyser (@RKeyser)
*Posted: 2025-07-29T21:09:31.289Z*

We’ve only been running this system through Method Editor, so I don’t know if it ever worked. I was looking into the API and that’s when we noticed it.

We put in a request to have someone come on-site to take a look. Thanks again for your help Brandon.

---

## [Reply #13] UCantBcereus (@UCantBcereus)
*Posted: 2026-02-13T16:56:25.302Z*

Hi All,

I had this issue pop up on a couple of Windows 10 LTSC PCs that I’m using for simulation purposes.

I had someone on my IT team help troubleshoot this, and we looked at the Windows Event Viewer. We found:

Description: A .NET application failed.  
Application: Hamilton.WebAPI.Host.exe  
Path: C:\Program Files (x86)\Hamilton\Bin\WebAPI\Hamilton.WebAPI.Host.exe  
Message: You must install .NET to run this application.

App: C:\Program Files (x86)\Hamilton\Bin\WebAPI\Hamilton.WebAPI.Host.exe  
Architecture: x86  
App host version: 6.0.15  
.NET location: Not found  
“”“”“”“”“”“”“”“”“”"

It was strange because Venus was working just fine on these, and randomly stopped working. I suspected that a standard update patch from our IT team broke something. To resolve the issue, we had to install(from

<https://dotnet.microsoft.com/en-us/download/dotnet/6.0>):

- .NET 6.0 Runtime x86
- .NET 6.0 Desktop Runtime x86
- [ASP.NET](http://ASP.NET) Core 6.0 Runtime x86  
  NOTE: MUST be 32-bit (x86) versions.

After installing these 3 components, we were able to get Venus working again. Hope this helps someone in the future!

---
