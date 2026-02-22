# Venus Downloads for Dev Work

- **Topic URL:** https://labautomation.io/t/venus-downloads-for-dev-work/282
- **Topic ID:** 282
- **Total Posts:** 40

---

## [Question #1] Luke Witt (@LukeWitt)
*Posted: 2022-09-07T00:07:00.477Z*

Interested in hearing if anyone has been able to secure a copy of Venus for development work without having an actual Hamilton. Would love to try and work on some independent features/libraries without the need to burden an employer with a request for resources

---

## [Reply #2] Samuel Mohler (@smohler)
*Posted: 2022-09-07T01:49:28.742Z*

I have it on a laptop at home. You can install it on any windows laptop. Never tried any mc - pc bootcamp stuff so can’t attest.

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) can you upload the Venus installer?

---

## [Reply #3] Gareth Price (@Gareth)
*Posted: 2022-09-07T09:10:20.801Z*

I got the .iso files when I went on their workshop, and have it on VMs. I’m sure Eric can upload it.

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-07T11:43:58.473Z*

Use ~~[this link](https://download.hamiltonsupport.com/wl/?id=jOI3NAJKZhXPLRu2WY6ZvTrNwr0sTwJC)~~ for the VENUS four installer

Admin edit: [updated link](https://download.hamiltonsupport.com/wl/?id=7kDYflsz630Vp9uLwYjGvCVb4Gp0i8sG)

---

## [Reply #5] Luke Witt (@LukeWitt)
*Posted: 2022-09-07T12:24:32.054Z*

Much appreciated Eric, thank you! Hoping to have some cool stuff to contribute to the user libraries in the near future ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #6] Me (@luisvillaautomata)
*Posted: 2022-09-08T05:30:21.093Z*

I do most of my work on an M1 Mac using VM’s…

Just as an FYI.

---

## [Reply #7] hoai nguyen (@chips-a-hoai)
*Posted: 2022-09-14T03:42:15.173Z*

[@luisvillaautomata](/u/luisvillaautomata) I tried installing venus on an M1 macbook using Parallels VM but couldn’t because of the SQL Drivers. How did you get past it? What VM did you use?

---

## [Reply #9] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2022-09-14T14:47:24.267Z*

VMware (Workstation, but Player is fine too) with a Windows 10 guest works great for my team.

~William

---

## [Reply #10] Luke Witt (@LukeWitt)
*Posted: 2022-10-20T21:08:39.163Z*

Did you ever figure this out? Running into similar issues

---

## [Reply #11] Me (@luisvillaautomata)
*Posted: 2022-10-20T21:09:14.901Z*

What issue?

---

## [Reply #12] Luke Witt (@LukeWitt)
*Posted: 2022-10-20T21:16:10.317Z*

I’m unable to get the Hamilton SQL Server up and running on a Parallels VM (M2 Mac) running Windows 11 ARM (only OS available to me at this time). I have tried tweaking a few things like login credentials but server start up just times out. [@luisvillaautomata](/u/luisvillaautomata), what’s you’re VM set up if you dont mind me asking?

---

## [Reply #13] Me (@luisvillaautomata)
*Posted: 2022-10-20T22:38:15.736Z*

How are you testing this on Venus? Let me look at my build

---

## [Reply #14] hoai nguyen (@chips-a-hoai)
*Posted: 2022-10-21T01:39:08.956Z*

Only solution was to downgrade to a 2019 macbook pro ![:frowning:](https://labautomation.io/images/emoji/twitter/frowning.png?v=12 ":frowning:")

---

## [Reply #15] Chris Henderson (@ChrisH)
*Posted: 2022-11-10T13:46:14.582Z*

Hi Luke, did you ever find a solution to this? I’m running into the same issue trying to establish a connection

---

## [Reply #16] Luke Witt (@LukeWitt)
*Posted: 2022-11-10T17:13:34.426Z*

Hey Chris, I was able to get a new server set up through the system configuration editor. I believe it’s in the database connection settings, there’s an option to prepare a new server. The default Hamilton server failed to start so I created a new SQL express server and used Venus to prepare that. Appears to be working without issue. Hope that helps!

---

## [Reply #17] Anatoly Myaskovsky (@thetoly)
*Posted: 2022-12-07T19:55:35.290Z*

Hi Luke, similarly to what I think you were seeing, I’m trying to install Venus on my Parallels system. What I’m seeing is a failure of the SQL Server Windows Service to remain running. I have tried to prepare a server but when testing this connection I’m still seeing an error:  
Cannot open database connection…error 26 - Error locating server/instance specified.  
Any insight would be amazing. Thanks!

---

## [Reply #18] Luke Witt (@LukeWitt)
*Posted: 2022-12-07T21:38:08.710Z*

Been meaning to reply to [@chips-a-hoai](/u/chips-a-hoai) about this as well. I haven’t had a chance to set up a fresh parallels instance yet to refresh my memory, but here’s the gist:

I followed [this guide](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Guides%2FSQL%20Server%20Database%20Manual%20Installation%20v1.pdf&mode=grid&download=1) for installing a new SQL server instance which I left under the default name of SQLEXPRESS.

During the install, you may need to do some repair/install steps to download the correct packages for Windows 11 ARM. I think the original Venus install skips these checks which causes the initial issue. Once the new SQL server is set up, go to your system configuration editor and update the vector database connection setting with the credentials for the SQL server you just set up.

I believe that was all I had to to do, let me know if you run into issues and I can try to help troubleshoot!

---

## [Reply #19] Gareth Price (@Gareth)
*Posted: 2022-12-08T09:37:20.223Z*

I’m interested to hear that several people are having issues with VMs. Are you on apple or intel chips?  
I use Parallels, with a Windows 11 machine and have had no issues at all… I’m on a 2014 iMac though…

---

## [Reply #20] hoai nguyen (@chips-a-hoai)
*Posted: 2022-12-08T16:44:59.549Z*

this is specific to the M1 macbooks. [@LukeWitt](/u/lukewitt) how were you able to install the SQL server? When I tried installed MS SQL Server 2014, it wasn’t supported by the M1 chip.

---

## [Reply #21] Me (@luisvillaautomata)
*Posted: 2022-12-08T17:13:08.281Z*

Does the 2019 instance of the SQL server work with Hamilton software?

---

## [Reply #22] Luke Witt (@LukeWitt)
*Posted: 2022-12-08T17:27:58.767Z*

[@Gareth](/u/gareth) Mine is set up with an M2 Macbook Pro

[@chips-a-hoai](/u/chips-a-hoai) I believe the Windows 11 version that I installed came with SQL server 2014 pre-loaded, or it was installed when I set up Venus initially, not sure which since I didn’t check before running the installer, but I didn’t need to install it manually. Sorry, I know that’s not super helpful. Might be M1 vs M2 thing (but I’d be kinda surprised).

---

## [Reply #23] Simon Pollack (@SRP)
*Posted: 2022-12-16T12:52:21.464Z*

I’d also be very interested in a setup guide for SQL server which isn’t end of life!

Being able to install SQL server 2019 and have it work happily with Venus would be fantastic

---

## [Reply #24] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2022-12-21T23:09:54.060Z*

Hi [@SRP](/u/srp),

I tested out an install of SQL Server Express 2019 in my VMware VM and followed the guide we have written (I believe it was shared by Eric, and I was assuming that’s what is being referred to here) and I was able to install the software without issue and it seems to be communicating with VENUS without any problems. Is there anything in particular that needs improvement in the guide? I can’t speak to anything Linux or Mac related, but on Windows 10 it is working as intended. Please let me know if there’s a discrepancy.

I see 2019 has a lot of extra features. You will likely want to uncheck anything that wasn’t on the original guide, such as Machine Learning Services, Full-Text and Semantic Extractions for Search, Client Tools SDK, Client Tools Backwards Compatibility, and Client Tools Connectivity. I only left the 3 items the guide listed for my manual installation.

~William

---

## [Reply #25] Stefan Golas (@Stefan)
*Posted: 2022-12-22T19:35:43.178Z*

This link no longer works FYI

---

## [Reply #26] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-12-22T21:05:02.515Z*

Hi Stefan,

Here is an [updated link](https://download.hamiltonsupport.com/wl/?id=7kDYflsz630Vp9uLwYjGvCVb4Gp0i8sG).

Please do not re-post outside of this forum.

Thank you,

-Eric

---

## [Reply #27] Stefan Golas (@Stefan)
*Posted: 2022-12-22T21:28:14.680Z*

Ok I will keep that in mind. Someone emailed me asking for the link, can I direct them here?

---

## [Reply #28] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-12-22T21:37:42.508Z*

Yes, that would be great!

---

## [Reply #29] Stefan Golas (@Stefan)
*Posted: 2022-12-22T21:45:03.623Z*

Thanks!

---

## [Reply #30] Kalpesh Gupta (@Kalpesh)
*Posted: 2023-01-12T02:18:33.292Z*

Use DBPlus ( sql clous version) for Venus. u dont need SQl on your computer.

---

## [Reply #31] Gareth Price (@Gareth)
*Posted: 2023-01-12T09:28:34.911Z*

Hi Kalpesh, could you please explain more? What do you use DBPlus for? What advantages does it have?

---

## [Reply #32] Kalpesh Gupta (@Kalpesh)
*Posted: 2023-01-12T15:43:52.738Z*

DBplus is a version which Hamilton sell. Where u dont need sql on your computer. You can use a cloud based sql server. So you dont have to worry about installing on computer. Specifically for Mac or VM.

---

## [Reply #33] Gareth Price (@Gareth)
*Posted: 2023-01-13T13:31:41.708Z*

Ah I see, thanks Kalpesh.

---

## [Reply #34] Oliver Sanderson (@OliverSanderson)
*Posted: 2023-08-08T22:37:00.927Z*

[@LukeWitt](/u/lukewitt) I just went through the process of getting VENUS 5 up and running on an M1 Mac in Parallels (Windows 11), so I wanted to add to what you’ve mentioned here since it was very helpful.

The main additional step I needed was to install SQL Server Express 2014 (I went with 32 bit because I read elsewhere that it might play nicer with Apple silicon, but 64 bit might work as well - I didn’t test). I installed SQL Server before installing VENUS, and then after following the guide you linked everything seems to work great.

I did have to install SQL Server manually (couldn’t just let VENUS do it) as the version of VENUS I was using would try to install SQL Server 2019, which would fail and crash the VENUS installer.

---

## [Reply #35] Me (@luisvillaautomata)
*Posted: 2023-08-09T00:15:03.357Z*

Ah thanks for the reminder, I had big time issues with SQL Server 2019 on the M1 so I installed an older version.

Also had the same issue for a personal project earlier this year so I just ended up hosting the SQL database on Azure which was much easier to maintain than I ever imagined. There’s a workaround for newer versions but I don’t want to spin up a Docker container for it.

Maybe it’s a good “learning Docker” project but eh.

---

## [Reply #36] Simon Pollack (@SRP)
*Posted: 2025-05-19T10:34:59.174Z*

Hi All

What is the likelihood of making a version of Venus 6 available for dev work? I was lucky enough to be shown an earlier version of Venus 6 over remote desktop, but it would be very helpful to have a version which could be installed for dev work prior to requesting a firmware upgrade to our instruments

Is Venus 6 too bleeding edge to be released in the same way that Venus 4 has been?

---

## [Reply #37] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-05-19T14:02:12.716Z*

I can’t post VENUS 6 to download but for customers that are eager to evaluate the latest version and determine an upgrade plan, I would recommend reaching out to your local sales and support team for options. Please let me know if you need any assistance getting in touch with them!

---

## [Reply #38] Kalpesh Gupta (@Kalpesh)
*Posted: 2025-05-27T12:55:30.415Z*

We upgraded Venus 6 and Windows 11 and didn’t saw any major bugs. Also Converting methods is not that hard. There are some libraries which need to be updated and then Method need to be updated as some have more variables

---

## [Reply #39] hoai nguyen (@chips-a-hoai)
*Posted: 2025-08-07T16:52:54.795Z*

I am not sure if it’ll help anyone, but if you are looking to install Venus using an Apple M chip, you can use Parallels. Here are the [instructions](https://kb.parallels.com/129699?clientId=529768613.1671232412&sessionId=1714586016).

---

## [Reply #40] hoai nguyen (@chips-a-hoai)
*Posted: 2025-10-10T21:56:33.677Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) do you have a link to the latest Venus 6.3 version for download? Thanks.

---

## [Reply #41] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-10-13T13:01:51.541Z*

If you are interested in upgrading or want a download to evaluate, please get in touch with your local sales and support contacts. Let me know if you need any assistance in getting in touch with them!

See post linked below for more info:

![](images/282_001_1720_2.png)
[New VENUS Software Release - 6.3.2](https://labautomation.io/t/new-venus-software-release-6-3-2/6631) [Hamilton (Venus)](/c/hamilton-venus/7)

> I am happy to inform you all of the release of VENUS 6.3.2. This version is compatible with STAR, STAR V/VANTAGE, NIMBUS, and NIMBUS 96 and adds support for the new Fluid Motion arm and X1 Channels.
> See links below for the latest manuals:
> [Operator’s Manual VENUS 6.3.2](https://download.hamiltonsupport.com/wl/?id=IotQ7bicDxb4plSUvqTCnh4UoZgibjQq)
> [Programmer’s Manual VENUS 6.3.2](https://download.hamiltonsupport.com/wl/?id=wgu94z36oarpG8IiZWQUn8tyewY1ALI3)
> Features added since 6.2.1
> .NET
> Update VENUS for .NET 8 compatibility
> (still needs .NET 3.5 for the deck editor and legacy Run Control deck view)
> GUI
> Add a button to refresh the Trace View…

---
