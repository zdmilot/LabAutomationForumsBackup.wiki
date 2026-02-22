# New VENUS Software Release

- **Topic URL:** https://labautomation.io/t/new-venus-software-release/1737
- **Topic ID:** 1737
- **Total Posts:** 57

---

## [Question #1] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-06-22T21:10:43.901Z*

Hi all,

I’m excited to share that the updated VENUS software has been released! It boasts a completely refreshed GUI for operators. Its benefits include new Run Control features for modern navigation, an overview of method progress, access to historic run data, and more!

[![image](images/1737_001_ab8e8423af9c2f531111b8e71f57e09099f1de67_2_690x336.jpeg)

image1129×550 94.7 KB](images/1737_001_ab8e8423af9c2f531111b8e71f57e09099f1de67_2_690x336.jpeg "image")

See [this link](https://event.on24.com/wcc/r/4142462/16A020E39ECFA173566FA3B47AA584A9) for a recorded webinar that covers the new updates  
See [this link](https://download.hamiltonsupport.com/wl/?id=fn9iieiDXaT0cVakCWg4MqOUSCmVE41I) for the release notes for VENUS 6.0.1

**New instruments**  
New STAR instruments are shipping with this new version of VENUS this month. New STARv and VANTAGE are shipping with it in July.

**Existing instruments**  
Existing STAR and VANTAGE instruments can be upgraded to the new software (requires a firmware upgrade). VENUS 6 is compatible with methods from previous VENUS/VoV versions.

Please reach out to your local sales and support team for guidance on how to upgrade your instrument.

**OS Compatability**  
VENUS 6 was validated using Windows 10 and 11 Pro 64-bit setups

**Computer Specifications**

Minimum Required Computer Specifications

- Operating System: Windows 10 64-bit version LTSC 1809 or later
- Processor: 64-bit multi-core Intel or AMD CPU
- Memory: 8 GB of system memory
- Graphics: Direct X 11 or later compatible graphics device
- Storage: 40 GB of free space
- Communication: 100BASE-TX ethernet NIC for connection to Instrument

Recommended Computer Specifications

- Operating System: Current Windows 10 64-bit version LTSC
- Processor: Intel Core i7
- Memory: 16 GB of system memory
- Graphics: 1 GB VRAM, Direct X 12 or later compatible graphics device
- Storage: 250+ GB SSD with at least 40 GB of free space
- Communication: 2 x 100BASE-TX ethernet NIC, 5+ USB ports
- Display: 1920 x 1080 capacitive touch screen
- Power: Uninterruptible Power Supply (UPS) to avoid data loss

Minimum Virtual Machine Specifications

- Virtual Machine: Meets Minimum Computer Specifications above
- Host: Meets Recommended Computer Specifications above
- Number of Virtual Machines running in Host: 1
- Recommended Virtualization Software: Microsoft Hyper-V or VMWare Workstation

I’ll use this thread to post any other pertinent updates regarding this new release.

Thank you!

-Eric

---

## [Reply #2] Eli Fine (@Eli.Fine)
*Posted: 2023-06-26T15:24:03.661Z*

Thanks for the updates Eric!

Do you know if Hamilton is charging for the associated firmware upgrades to enable Venus6 (on STAR/let specifically)? If so, could it be bundled for free with the free CO-RE II channel upgrades that Hamilton is offering (which require a service engineer on-site anyway)?

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-06-26T15:43:33.229Z*

Hi Eli,

Customers under service contract or warranty can get the new VENUS upgrade free of charge so long as it occurs during a scheduled visit or PM. So, a CO-RE II upgrade would be a good opportunity.

For customers not under contract or warranty, please reach out to your local sales team.

Thanks,

-Eric

---

## [Reply #4] anon (@anon)
*Posted: 2023-06-26T16:59:51.545Z*

I really wish you guys would add a simple undo function with a hotkey in the editor. Would make mine and many others’ life a lot easier, and I’d prefer that over all the fancy GUI stuff

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-06-26T18:29:52.999Z*

Hi anon,

Yes, this is an oft-requested feature request and it is included on the roadmap for future VENUS builds. My understanding is that it’s not an “easy” addition - it would have been prudent to have such a function from the onset.

That being said, I would like to have an undo as well!

For other suggestions, please check out and contribute to the VENUS feature request thread linked below!

<https://forums.pylabrobot.org/t/venus-feature-requests/248>

Thank you,

-Eric

---

## [Reply #6] Bradley Bare (@BirdBare)
*Posted: 2023-06-26T19:20:10.947Z*

Does this update include the new method editor that works with Vantage, Star, and nimbus platforms or is that coming later? I did not see that showcased in the webinar. If not, do we still need to use Instinct to train the track gripper?

Edit:  
I did not see this specifically mentioned in the release notes either.

---

## [Reply #7] Gareth Price (@Gareth)
*Posted: 2023-06-27T08:42:35.250Z*

I just went to a Hamilton Innovation Day. They’ve basically stopped Instinct and coalesced everything under Venus - there isn’t a new method editor.So I assume you’d have to do any training in there.

---

## [Reply #8] Bradley Bare (@BirdBare)
*Posted: 2023-06-27T15:30:42.260Z*

Yay! Thank you

---

## [Reply #9] Me (@luisvillaautomata)
*Posted: 2023-06-27T16:00:44.706Z*

Wow… RIP INSTINCT

One of the worst disasters in lab auto software history?

---

## [Reply #10] Jason DesRosiers (@JDesRo)
*Posted: 2023-06-27T16:06:25.195Z*

Not so much a disaster for the industry. For the product line… I’d say so. Seriously stifled adoption of the platform as was predicted by a number of people and advised against. Some companies just have to learn the hard way I suppose. Hopefully they have all of their current Vantage users in mind and will be providing backwards compatibility and firmware updates to support this. This looks like a very welcome improvement and I look forward to using it in the future.

---

## [Reply #11] Me (@luisvillaautomata)
*Posted: 2023-06-27T16:21:24.344Z*

I never used INSTINCT but Hamilton’s own folks in the field told me it was a disaster, what were the worst things about it?

---

## [Reply #12] Jason DesRosiers (@JDesRo)
*Posted: 2023-06-27T16:29:45.512Z*

If you are really interested send me a direct message. It is great to see they are making strides to rectify the situation.

---

## [Reply #13] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-06-27T18:26:40.802Z*

Hi [@BirdBare](/u/birdbare),

This release will be covering the STAR and VANTAGE platforms, with both having separate installers. VENUS 6 is not released for the NIMBUS. The installs must also exist on separate computers. The platform-agnostic software is still planned for the future, though.

While INSTINCT V is being phased out, this release of VENUS 6 does not have TrackGripper teaching functionality, so paths still need to be taught in INSTINCT V (v2.3) and exported. The TrackGripper teaching functionality is planned to be added as soon as possible.

Thank you,  
Dan

---

## [Reply #14] Bradley Bare (@BirdBare)
*Posted: 2023-06-27T18:33:58.384Z*

Thanks for the clear update!

---

## [Reply #15] Florian Werner (@Florian)
*Posted: 2023-06-28T07:00:03.503Z*

I second that - was happy to see it die and can’t deny having at least a tiny bit to do with it.

---

## [Reply #16] hoai nguyen (@chips-a-hoai)
*Posted: 2023-06-29T20:22:02.630Z*

Totally agree. I was pretty excited about the Vantage when it first came out only to learn that it wasn’t backwards compatible and the limitations that came along with the new Instinct software. That’s when conversations about buying one went out the door.

---

## [Reply #17] Derek (@DerekDulek)
*Posted: 2023-06-30T18:15:10.929Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) is there a relase date for the new Venus API?

---

## [Reply #18] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-06-30T18:42:51.696Z*

Hi Derek,

The API is included by default with the VENUS six installation. For integrators, please reach out to our product manager for software - I believe you have his contact info! ![:wink:](https://labautomation.io/images/emoji/twitter/wink.png?v=12 ":wink:")

-Eric

---

## [Reply #19] Derek (@DerekDulek)
*Posted: 2023-07-03T19:27:22.872Z*

Thanks [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)

---

## [Reply #20] Eli Fine (@Eli.Fine)
*Posted: 2023-07-05T20:24:51.955Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) - in the Webinar you linked in your original announcement, Alvaro mentioned that NIMBUS support was lagging the initial release by about a month. Is that still accurate…and therefore NIMBUS might be supported by end of July? Or has that shifted and we shouldn’t expect NIMBUS support for substantially longer?

---

## [Reply #21] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-07-05T20:49:52.921Z*

Hi Eli,

Latest update is Fall 2023 for VENUS 6 for NIMBUS!

Thanks,

-Eric

---

## [Reply #22] Eli Fine (@Eli.Fine)
*Posted: 2023-07-05T21:38:35.663Z*

That’s great it’s moving up!

“Fall” is pretty vague…do you at least have a definition of the “end of fall”…? Is Dec 21st what you consider the end of fall since that’s technically the first day of winter? Or are you thinking “by end of Q3”…?

---

## [Reply #23] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-07-06T12:37:58.754Z*

Hi Eli,

I was told Fall 2023, but as soon as I have a more accurate date, I will be sure to let you all know! That being said, even if I had a specific date, I would take it with a grain of salt as there are often delays depending on the results of QA testing.

-Eric

---

## [Reply #24] UCantBcereus (@UCantBcereus)
*Posted: 2023-07-10T20:15:02.238Z*

Does Venus 6 still rely on Microsoft SQL Server 2014? Or does it incorporate a newer version? If not, does Hamilton have a plan moving forward to account for Extended Support ending in July 2024?

Thanks!

---

## [Reply #25] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-07-10T21:05:32.317Z*

VENUS 5 and 6 both use Microsoft SQL Server 2019!

-Nick

---

## [Reply #26] UCantBcereus (@UCantBcereus)
*Posted: 2023-07-11T12:12:01.027Z*

Thanks [@NickHealy\_Hamilton](/u/nickhealy_hamilton) for confirming, I appreciate it!

---

## [Reply #27] Keenan (@KJarvis)
*Posted: 2023-07-12T15:29:08.299Z*

Hi [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) , any details on the Venus 6 Rest API? Last I heard it was slated for a later release (Maybe late Fall if I remember right), is this still the case?

---

## [Reply #28] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-07-12T15:42:48.337Z*

Hi Keenan,

The API is included by default with the VENUS six installation.

The API has a SwaggerUI to view all the functions available, although it´s disabled by default. To enable SwaggerUI:

- Edit ProgramFiles(x86)\HAMILTON\Bin\WebAPI\WebAPI.Host.appsettings.json with a text editor
- At the bottom, set the “swaggerUIEnabled” setting to true
- Stop/start the “Hamilton VENUS WebAPI Host” service.
- Open <http://localhost:51745/swagger/index.html>

---

## [Reply #29] Luke Witt (@LukeWitt)
*Posted: 2023-07-12T15:51:15.866Z*

Any plans to release this version to the public for development work? Have loved being able to download and Venus 4 on my personal machine, hoping to do the same with Venus 6!

---

## [Reply #30] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-07-12T15:59:04.104Z*

For customers with systems under warranty or service contract, the software is free and upgrades are typically free so long as they coincide with a PM. Otherwise, the software is available for purchase.

---

## [Reply #31] Luke Witt (@LukeWitt)
*Posted: 2023-07-12T16:05:22.313Z*

That’s great for current customers, unfortunate for those who might be considering adopting the software. Would love to be able to recommend Venus 6 but without a thorough test drive I don’t think I’d be comfortable doing that.

---

## [Reply #32] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-07-12T16:34:54.415Z*

For demos and evaluations, I recommend reaching out to your local sales team to see what accommodations can be made. If you need any help getting in touch with them, please let me know!

---

## [Reply #33] UCantBcereus (@UCantBcereus)
*Posted: 2023-07-19T19:19:22.827Z*

Question about Virtual Machines for Venus 6. Has Hamilton done any testing to see if this works on Windows 2019 Server?

---

## [Reply #34] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-07-19T19:48:59.357Z*

As long as the virtual machine software you use to launch VMs is compatible with Windows Server 2019 as the host OS, and the VENUS 6 VM is generated with Windows 10 or 11 as the guest OS, then I don’t see why you would have an issue running a VENUS 6 VM.

VENUS 6 was validated for use with Windows 10 and 11, and would not have been tested against other operating systems.

-Nick

---

## [Reply #35] Bailey Randolph (@randob)
*Posted: 2023-07-26T11:46:47.202Z*

Hello,

I wanted to post something here to the forum, in the case that it might help others when they upgrade to Venus 6. Recently we just had our 1.3 Hamilton Vantage upgraded to Venus 6 but ran into a couple of bumps in the road after the upgrade was completed. On top of our Hamilton we have a HEPA hood/fan and when we went to run some of our methods that uses this fan we ran into a syntax error on the new software, while it was analyzing the script, that read “The key SOFTWARE\Phoenix\Instruments\HxFan\Command could not be opened or does not exist”.

After a couple emails and failed attempts of trying to install new drivers for the HEPA fan/hood, our local FAS had to come on site to try and rectify the error himself. What he ended up doing was retrieving an even newer version of an installer for the HEPA hood, and then created a new script for us that would call on the new driver and turn the fan/hood on.

The next day after our FAS completed all of this I then exported all of the scripts I knew that called on the old driver of the HEPA hood, and removed all of those steps and removed this line of HSL code: global device HxFan (“Organoid Screening Methods\OrganoidScreening\_VantageProduction\_DeckLayoutV4\_2023.lay”, “HxFan”, hslTrue);

This then allowed me to open the scripts on the computer with the new Venus 6 update and input the new coding for the new driver of HEPA hood that our FAS created. I was then successfully able to load a method and start it with the HEPA fan/hood running.

Moral of the story is, make sure that when you do upgrade to Venus 6 that you have the newest driver for the HEPA hood and try to start a method before they leave to ensure that you do not run into any errors.

Let me know if anyone else has any questions in regards to this!

---

## [Reply #36] Emile (@Emile)
*Posted: 2023-09-13T14:43:47.196Z*

Hello,

Another warning, any submethods saved with venus6 won’t be compatible with venus5.

This seems like no biggie, but many libraries are SMTs, so if you edit one of those, you won’t be able to use it in any Venus 5 methods.

We use git repositories to keep our team’s libraries up to date. After one team member made changes to a library and pushed it to the repo, we couldn’t even open any method that referenced that library. we thought the methods got corrupted, but eventually realised that the issue was Venus 6 incompatibility.

Be careful with libraries saved in venus 6

cheers

---

## [Reply #37] Gareth Price (@Gareth)
*Posted: 2023-09-14T08:29:46.409Z*

That’s really good to know, thanks [@Emile](/u/emile). Do you know what its changing under the hood, when you open an existing v4 smt and then saving in v6? Is it changing any of the hsl? Or just the checksum or something?

Is this intended behaviour [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) [@NickHealy\_Hamilton](/u/nickhealy_hamilton)?

---

## [Reply #38] Emile (@Emile)
*Posted: 2023-09-14T11:26:57.874Z*

[![image](images/1737_001_d2c6abdacb10eaf8e0f41ba2583060763fc3ab0d_2_690x210.png)

image1859×566 30.6 KB](images/1737_001_d2c6abdacb10eaf8e0f41ba2583060763fc3ab0d_2_690x210.png "image")

  
This is a dif of a blank smt’s .his file. No differences there except the name, timestamp and checksum

---

## [Reply #39] Emile (@Emile)
*Posted: 2023-09-14T11:33:54.824Z*

If we dif the smt however:  

[![image](images/1737_001_23cb8d42a60d537c108f3b486c423384e803586c_2_690x120.png)

image1865×325 24.9 KB](images/1737_001_23cb8d42a60d537c108f3b486c423384e803586c_2_690x120.png "image")

  
Line 1 is a few thousand characters long and also have differences.  
Line 6 has an additional parameter for Venus6  
Line 12 ends with 5 in Venus6 where it ends with a 4 in venus5

If I change lines 6 and 12 manually I get a “reached end-of-file while parsing …” error.

---

## [Reply #40] Julian (@Julian)
*Posted: 2023-09-14T13:18:34.763Z*

Hi Emile, in order to manually modify an smt file in a text editor you need to first convert it to ascii format using the HxCfgFilConverter located at C:\Program Files (x86)\HAMILTON\Bin. After doing so, the file is easier to read and your approach should work.

---

## [Reply #41] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-09-14T14:07:15.530Z*

Hi all,

My apologies - in hindsight, I should have provided some information on known incompatibilities.

- VENUS 6 methods will not open in previous versions of VENUS
- VENUS 6 liquid classes will not open in previous versions as the VENUS 6 liquid class dataset now incorporates a new field for MagPip parameters.

Legacy libraries:

- ASW 3.1 (obsolete) does not work with the new Run Control GUI
- ASW Custom Vector Dialogs <=1.1.2 does not work with the new Run Control GUI. [A compatible v1.1.4 version is available.](https://download.hamiltonsupport.com/wl/?id=dRvBtM7Ko4e9GXsnBdU6u2PkAJsw2N3O)
- HSLDeckVisualize - UpdateLoadedLabware to blink an item does not work with the new Run Control GUI. This will be fixed in an upcoming patch.
- Step Tracker <=1.61 does not work with the new Run Control GUI. [A new compatible v1.62 version is available](https://download.hamiltonsupport.com/wl/?id=3Ukm78cQ3LmCc71JGvHXnvnsVQAbBi4R).

I’ll work on getting more clarification on the lack of forward/upward compatibility, but historically with VENUS, it’s been discouraged as there may have been updates to core libraries and functions in newer versions that weren’t compatible with older versions.

-Eric

---

## [Reply #42] hoai nguyen (@chips-a-hoai)
*Posted: 2023-09-14T15:14:23.223Z*

I also wanted to add when using the shell command, Venus 6 will not open the command prompt when using /K. There’s no way to continue without having to reboot the computer.

---

## [Reply #43] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-09-15T13:01:53.642Z*

Happy Friday, everyone!

As others already alluded to in the thread, there was a reformatting in the med and smt structure with VENUS 6 that prevents them from opening in earlier revisions. Good news is that a patch is forthcoming that will address this and in the interim, [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) created a method to convert the files.

- [Convert VENUS 6 file](https://download.hamiltonsupport.com/wl/?id=Sc4Iodmu6bd7WWXPxbui3Hu8cqwPjjBc)

This method isn’t “official” and neither the method or the patch will address all compatibility concerns. For new functions such as the expanded If/Else command, there will be syntax errors when importing into earlier versions.

I should note that the patch is different than the planned service pack. As soon as I get more info on those, I will be sure to share the news on the forum!

-Eric

---

## [Reply #44] hoai nguyen (@chips-a-hoai)
*Posted: 2023-12-06T17:20:36.540Z*

I am encountering a bug with the Deck Layout Editor. I am unable to select desired labware that are stacked on each other. I’ve tried sending the undesired labware backwards, but still unable to select it. Is this a known bug?

---

## [Reply #45] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-12-06T17:50:46.968Z*

Hi Hoai,

In 3D mode, if you right-click anywhere off-deck, you can select Select Labware, which shows a list of all labware on the deck. Select the labware you want and it will highlight it and from there you can adjust it.

![image](images/1737_001_8bbc040bd404eeaebed030cb253f468e64807495.png)

I’m seeing issues with the send to forward/back functions though in 2D mode so I will follow up internally.

---

## [Reply #46] hoai nguyen (@chips-a-hoai)
*Posted: 2023-12-06T18:26:54.404Z*

That works. Thanks Eric. I was using 2D before.

---

## [Reply #47] Wolfgang Jörg (@joergw)
*Posted: 2025-06-04T09:02:40.374Z*

Hi Eric,  
we are planning to switch from COM interface to the Venus WebAPI. Is there more documentation available than in the swagger html?  
Best regards  
Wolfgang

---

## [Reply #48] Nick Healy (@NickHealy_Hamilton)
*Posted: 2025-06-04T14:37:20.393Z*

Hi Wolfgang,

Yes, there is now an available draft of the API manual, as well as several code examples. This is posted and discussed in a separate thread, which you can find here:

![](images/1737_001_48.png)
[Hamilton Venus 6 COM Interface - Different from Venus 4](https://labautomation.io/t/hamilton-venus-6-com-interface-different-from-venus-4/5834/14) [Hamilton (Venus)](/c/hamilton-venus/7)

> In this link you can download:
> Code samples in .NET, React and Angular
> REST API Programmer´s manual (6.3 draft)
> A simple test HTML to demo the basic functions to load/start/unload a method and get the run state.
> A powershell to enable SwaggerUI. It must be run from an elevated PowerShell (Start > PowerShell > Run as Admin). The script will update the needed json file, restart the VENUS services and open SwaggerUi in the browser.
> Alternatively can follow the instructions in the text file to …

Thanks.

-Nick

---

## [Reply #49] Wolfgang Jörg (@joergw)
*Posted: 2025-06-09T16:46:07.824Z*

Hi Nick,  
thank you for very fast response. I did some testing with the Rest API. It worked fine so far. I used “Put api/v1/vector/execution/input” to set variables in Venus. That worked great. Now my questions.

1. Is there a possibilty to read variable values during or after the run ?
2. I tried “Get api/v1/vector/file-management/runtime-data” with boolan switch false. But I always get “Runtime data results not returned.” The idea was to get the runGuid which I need in “Get api/v1/vector/file-management/trace-file”  
   Thank you very much and best regards  
   Wolfgang

---

## [Reply #50] Alvaro (@AlvaroCuevas_Hamilton)
*Posted: 2025-06-11T13:55:54.816Z*

Hi Wolfgang,

if running VENUS 6.2 or higher, it´s recommended to use v2 of the API, check the selector on the top right of the Swagger UI:  

[![image](images/1737_001_12a65aa60c714e2d9bf5ba557afe6d227d013e9c_2_690x109.png)

image1321×209 14.3 KB](images/1737_001_12a65aa60c714e2d9bf5ba557afe6d227d013e9c_2_690x109.png "image")

1. There is currently no built-in API function to GET method variables at runtime, but the method could be written to have a parallel function running at all times to listen for new requests (either with cURL or using the custom HTTP library) from your controlling software and send back any requested variable information.
2. To get the runGUID, once the run has started call `/api/vector/v2/files/runtime-data`

The last entry will be the current run, including its runGUID.  

[![image](images/1737_002_42a986fbc3802bda3fc9c98a7cb6e8927125efb1.png)

image1258×678 22.3 KB](images/1737_002_42a986fbc3802bda3fc9c98a7cb6e8927125efb1.png "image")

You can set a custom date range filter when calling `runtime-data`:

[![image](images/1737_003_9f259c95d43253aa78851cab66e4ff1ae0de387d.png)

image810×374 7.78 KB](images/1737_003_9f259c95d43253aa78851cab66e4ff1ae0de387d.png "image")

Alvaro

---

## [Reply #51] Alvaro (@AlvaroCuevas_Hamilton)
*Posted: 2025-06-11T15:15:34.867Z*

In 6.2, you can also call `/api/vector/v2/execution/current-run-data`  
to get the run GUID:  

[![image](images/1737_001_d8461b69ea36a4a735bfaf72cb0a875071af450c_2_690x415.png)

image1456×876 33.7 KB](images/1737_001_d8461b69ea36a4a735bfaf72cb0a875071af450c_2_690x415.png "image")

---

## [Reply #52] Wolfgang Jörg (@joergw)
*Posted: 2025-06-12T16:42:29.409Z*

Hi Alvaro,

that is my problem. I have selected WebAPIHost V2. I have a methde running.

I used the call `/api/vector/v2/files/runtime-data`

But I get no response with data. What I observed is, that the time in the response ist 2 hours wrong. That means made the call 18:35:12

[![image](images/1737_001_461df620b37c9834b3c30de36de004cbed550cc1_2_690x482.png)

image1440×1006 33.6 KB](images/1737_001_461df620b37c9834b3c30de36de004cbed550cc1_2_690x482.png "image")

Do you have an idea?

Best regards

Wolfgang

---

## [Reply #53] Nick Healy (@NickHealy_Hamilton)
*Posted: 2025-06-12T16:56:37.302Z*

Hi Wolfgang,

Can you confirm that you have sample tracking enabled and a functional SQL server Vector database instance?

The runtime data functionality you are attempting to use requires the Vector database to be active during runs. You can check these settings in the system configuration editor:

[![image](images/1737_001_01dd2723995e1e6ddec43d42a2fa9e8c28c0d10a_2_690x245.png)

image1732×615 79.3 KB](images/1737_001_01dd2723995e1e6ddec43d42a2fa9e8c28c0d10a_2_690x245.png "image")

Thanks.

-Nick

---

## [Reply #54] Wolfgang Jörg (@joergw)
*Posted: 2025-06-12T17:10:43.016Z*

Yes

[![image](images/1737_001_3666d6af86f056e8b9ad38dcf1602e3e7be69556_2_690x481.png)

image1368×955 184 KB](images/1737_001_3666d6af86f056e8b9ad38dcf1602e3e7be69556_2_690x481.png "image")

---

## [Reply #55] Wolfgang Jörg (@joergw)
*Posted: 2025-06-13T15:30:57.441Z*

I found the problem. It’s related to my Venus installation. On my notebook, Trace Viewer and Run History show an error message. On an installation where Trace Viewer and Run History work, the REST API also works perfectly. Sorry to bother you with this problem.  
Best regards  
Wolfgang  

[![image](images/1737_001_7b49516a0c7b26d63e61afe2ffd9e4abb8a59bee_2_670x500.png)

image1040×776 69.9 KB](images/1737_001_7b49516a0c7b26d63e61afe2ffd9e4abb8a59bee_2_670x500.png "image")

  

[![image](images/1737_002_a266819c06333d131b2209a8deafc0d180aa0faa_2_655x500.png)

image1025×782 47.8 KB](images/1737_002_a266819c06333d131b2209a8deafc0d180aa0faa_2_655x500.png "image")

---

## [Reply #56] jblanc (@jblanc)
*Posted: 2025-06-16T16:31:08.265Z*

Hi Eric,

I noticed the link to release notes in this thread, and links in other threads to downloads are no longer working. Is there a new path for the shared folders?

Thank you!

---

## [Reply #57] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-06-16T16:33:20.938Z*

The site is currently down and we’ve been working on getting it set back up - it’s taking more time as we want to maintain the original links. My apologies for the delay and inconvenience.

---
