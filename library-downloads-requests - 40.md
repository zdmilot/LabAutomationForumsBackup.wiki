# Library Downloads? (Requests)

- **Topic URL:** https://labautomation.io/t/library-downloads-requests/40
- **Topic ID:** 40
- **Total Posts:** 228

---

## [Question #1] Samuel Mohler (@smohler)
*Posted: 2022-08-20T12:02:42.772Z*

Stefan? How can we share installers on this platform easily. I see we can share hyperlinks so is there a way we can share a hyperlink to like a download site so that we can distribute Hamilton libraries or VENUS itself on this platform?

**Admin edit:** Link to Hamilton-hosted library downloads  
<https://forums.pylabrobot.org/t/library-downloads-links/1052?u=stefan>

---

## [Reply #2] Stefan Golas (@Stefan)
*Posted: 2022-08-20T13:20:25.434Z*

I had an idea for a project recently for something similar to that. Basically a command line tool similar to pip that references a central repository. I think it would not be terribly hard for library files.

---

## [Reply #3] Samuel Mohler (@smohler)
*Posted: 2022-08-20T15:02:58.020Z*

I think just backing up from that and until some sort of automated `pip` type tool exists, using this forum we could share various library packages we’ve collected. Or even share the VENUS installer itself so people can play around themselves!

---

## [Reply #4] Stefan Golas (@Stefan)
*Posted: 2022-08-20T15:09:17.920Z*

Oh yeah of course! I actually dont know of any websites that host these kinds of files. I imagine links to a github repo would work just fine.

---

## [Reply #5] Carter Allen (@CarterAllen)
*Posted: 2022-08-22T19:23:56.062Z*

I would love to start hosting all labware .tmp files as well as libraries somewhere on github! Setting up a STARlet today, and just ran into an issue of having a carrier where Hamilton doesn’t have the .tmp file baked into venus.

---

## [Reply #6] Samuel Mohler (@smohler)
*Posted: 2022-08-22T22:02:03.854Z*

Oh man that would be great. So many random carriers or MFX carriers labs collect that exist as just “oh you have to copy and paste this file path and use search to find it.”

We could just share Dropbox links here for now.

---

## [Reply #7] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-08-29T16:29:39.502Z*

Hi all,

Please let me know if there are any particular libraries or labware that are of interest. The good thing is that we have a lot of libraries built and refined over the years, the bad thing is that we have a lot of libraries making it a challenge to curate and support!

I can set up a shared folder on Hamilton’s Resource Center, but I understand if you’d prefer to keep it on a site that is more platform agnostic - just let me know.

Also, we are actively working on our next iteration of VENUS (post VENUS five) that will incorporate more commonly used libraries, updated labware, etc - all of which is long overdue IMO! I am happy to try and help in the meantime!

-Eric

---

## [Reply #8] LordNorm (@LordNorm)
*Posted: 2022-08-29T18:35:15.955Z*

A shared folder would be great!

---

## [Reply #9] Samuel Mohler (@smohler)
*Posted: 2022-08-29T19:13:11.632Z*

Shared folder would be great.

---

## [Reply #10] Stefan Golas (@Stefan)
*Posted: 2023-02-10T15:42:43.221Z*

A post was split to a new topic: [Library Downloads (Updated Thread)](/t/library-downloads-updated-thread/1052)

---

## [Reply #11] Stefan Golas (@Stefan)
*Posted: 2022-08-29T19:52:29.783Z*

Wow this looks incredibly useful

---

## [Reply #12] Cole Yancey (@cyancey)
*Posted: 2022-08-30T01:48:57.993Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) you’re a legend for this! I always felt like libraries were this mythical creature only found on the USB of apps engineers.

Man of the people!

---

## [Reply #13] Gareth Price (@Gareth)
*Posted: 2022-08-30T13:36:31.156Z*

This looks fantastic! Thanks Eric. Do you have the http library?

---

## [Reply #14] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-08-30T13:42:09.066Z*

I just uploaded it!

---

## [Reply #15] Gareth Price (@Gareth)
*Posted: 2022-08-30T13:43:35.065Z*

Wonderful, thank you so much ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #16] bowlineknot (@bowlineknot)
*Posted: 2022-09-02T20:33:28.938Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)  
Do you have any libraries that help with managing timers, or creating timers dynamically?

Thank you!

---

## [Reply #17] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-02T20:57:03.858Z*

Can you please provide some more context in regards to the need/use case? Other than the default timer commands in VENUS, I am only aware of the timer commands in the Step Tracker library, which I have posted to the shared Libraries folder.

---

## [Reply #18] bowlineknot (@bowlineknot)
*Posted: 2022-09-02T21:32:42.239Z*

Hi Eric,

Thanks for sharing the step tracker library! I wasn’t aware that this library existed. Pretty cool to see and I like the new icons.

I think I was looking on a way to keep track of all the timers used in a method in an easy to read format. I may look into storing the names and time values into a arrays and then deploying them in my method, so when I need to adjust a timer I can just modify the value in the array rather than looking for that line of code to change it.

In regards to creating timers dynamically, I was just curious if there was something out there, not really looking to implement that in our process.

---

## [Reply #19] max (@max)
*Posted: 2022-09-04T09:24:25.032Z*

Hi Eric,  
Thanks for your great support, you indeed fill a vacuum here.  
I would appreciate to receive the ErrorSimulator library and the TrackLightHelper library or something similar to simulate error states and to control the front cover LEDs of the STAR.  
Thank you so much  
Max

---

## [Reply #20] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-06T14:03:11.748Z*

I’ll follow up and see if there are any solutions. If not, perhaps you can contribute these ideas and any others to the new thread for [VENUS feature requests](https://forums.pylabrobot.org/t/venus-feature-requests/248/2).

---

## [Reply #21] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-06T14:45:49.868Z*

Hi Max,

These two libraries have been uploaded to the shared folder!

Thanks,

-Eric

---

## [Reply #22] max (@max)
*Posted: 2022-09-06T16:23:48.228Z*

Again, thank you so much

---

## [Reply #23] Stefan Golas (@Stefan)
*Posted: 2022-09-08T03:41:50.362Z*

PyHamilton now ships with all of the .pkg (non-executable install) libraries that Eric posted. You can run `pip install pyhamilton` followed by `pyhamilton-config` and the libraries will be copied into your HAMILTON libraries folder.

---

## [Reply #24] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2022-09-08T18:16:56.786Z*

Just a quick note regarding Hamilton libraries. I assume everyone here is aware of the general rule regarding library installers (if it comes with an installer, it must be run, otherwise it won’t register any included DLLs), but for libraries provided as PKGs, there is an alternative approach for “installing” them automatically. Copy/Paste can result in incorrect directory references depending on the library itself and any differences in development environment (especially 32 vs 64 bit OS where Hamilton ends up in Program Files instead of Program Files (x86)) so if something is provided as a PKG file, it should be imported in most cases. This generally applies to all Methods and Submethod Libraries. Fortunately, VECTOR/VENUS comes with a command line tool for automatable importing of package files:

C:\Program Files (x86)\HAMILTON\Bin\HxMethodCopy.exe

You can find the help file in the same folder with all the available flags and examples, as well as how to use the tool to automatically generate Exports.

Is this a process that is already in use as part of the PyHamilton library installer? If not, I would recommend taking a look to see if it can help create a more robust install experience.

Sincerely,  
William

---

## [Reply #25] Stefan Golas (@Stefan)
*Posted: 2022-09-08T18:42:04.277Z*

Thanks that sounds very useful. Our copy+paste system definitely makes assumptions about the development environment (32 vs 64 bit) that could be problematic but I’ve never heard of a user encountering an issue with this. PyHamilton is only 32-bit compatible, which seems to cover almost everyone Ive encountered in the Hamilton user-space.

Are there other issues that you anticipate with a copy+paste approach? Maybe a moot point if these are already covered by the command-line tool you provide but I’m curious what there could be.

---

## [Reply #26] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2022-09-08T21:47:53.786Z*

Hi Stefan,

We could have a number of issues in a copy/paste scenario depending on what is being copied and pasted. Most Libraries and Submethod Libraries should be fine as long as they are simple, but more complex ones that refer to other custom or optional libraries would rely heavily on either the user having pre-installed the prerequisites or on everything being copied along with the Submethod Library files. Meanwhile, an Export/Import would include all associated files and be able to work immediately as long as none of the libraries were based on a separate DLL dependency.

When it comes to Layouts, Methods, and Labware, which have a large number of relative and absolute paths referenced throughout, copying and pasting is usually a problem unless the source and target paths are absolutely identical, which isn’t the case if you’re trying to reuse a piece of Labware or Library across all our software platforms that are VECTOR-based (NimbusChannel, Nimbus8, VENUS) as at least one of them uses “Hamilton Company” instead of “HAMILTON” as the root directory for everything. This is also the case if you’re using a 32-bit version of Windows vs. 64-bit since our software installs to Program Files (x86) on 64-bit but it goes to Program Files on a 32-bit Windows OS. As someone who has used Git at one point for source control, I can say that in most cases it’s fine as long as the source and target environments are mirrored, but that is a lot to expect if you cannot control the import environment in all cases, so I only used Git for source control and never for deployment.

That being said, there are also times when copying and pasting is preferred over importing, especially when dealing with different versions of VECTOR. Importing a package file from VECTOR 4.3 to a VECTOR 4.5 install can result in different core libraries being analyzed (if “Include original Hamilton files” is checked), for which you would want to say “No to All” on overwriting these files. In some cases, “No to All” or “No” for overwriting files on Import will result in the files still being copied, but to the Methods directory instead, so you still have them in the Import but they are not replacing the existing versions. The problem is that the Methods may then pick up the presence of that library in the Methods folder (and not bother looking for it in the Library folder as a result) and result in various errors, usually shown as a syntax error in the method analysis step. It is therefore advised to clean up the Methods folder of any Library files after importing to make sure there are no duplicate libraries.

So, all in all, it’s not really a one-size-fits-all solution for either approach and should probably be evaluated in each case for minimizing potential complications. If you do run into issues using one approach, it’s good to have the alternative available.

~ William

---

## [Reply #27] Stefan Golas (@Stefan)
*Posted: 2022-09-08T22:23:55.767Z*

Thats extremely informative, thank you!

---

## [Reply #28] max (@max)
*Posted: 2022-09-09T06:52:39.162Z*

We have also experienced that there can be problems if library files with the same name exist several times, e.g. in subfolders. Venus may then have problems with the assignment and use the wrong library file(s).

---

## [Reply #29] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-09T13:05:49.489Z*

Right, the common culprits are the ASW libraries. I uploaded a [quick guide](https://download.hamiltonsupport.com/wl/?id=VhDqWBeYwxS1SLu55OHDVs6bi397qVBT) that provides an overview of the issue and correction. The software team is aware of the duplication issues so hopefully, it will be remedied in future versions of VENUS.

---

## [Reply #30] Samuel Mohler (@smohler)
*Posted: 2022-09-09T13:30:18.492Z*

This reminds me! Can you upload any better guides or help docs on utilizing the ‘HSLExtension’ library. Specifically some examples using the dictionary function.

---

## [Reply #31] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-09T13:36:55.104Z*

I’m sorry, but I don’t have any additional guides for the HSL Extensions library. I can have someone draft a demo method that provides more of an overview of the Dictionary function. I haven’t personally used that sub library, but then again, I don’t get to program as much as I used to!

---

## [Reply #32] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-09T17:29:30.562Z*

Please see [this link](https://download.hamiltonsupport.com/wl/?id=MUQOYXR5AVdh3pZn5Jl3peTEVk1lRFBZ) for an example method showing off the Dictionary library. The example/use case in the demo method is a dictionary where the keys are barcodes (unique strings) and the values are Labware IDs, so it allows for sequence on the fly building based on barcode.

---

## [Reply #33] bowlineknot (@bowlineknot)
*Posted: 2022-09-09T18:13:35.889Z*

Thanks for the quick guide! We struggled with this particular issue before, and it was hard to troubleshoot when I didn’t know what was causing it specifically.

---

## [Reply #34] Stefan Golas (@Stefan)
*Posted: 2022-09-11T15:30:56.801Z*

If anyone has access to the library for integrating the Hamilton pH module could you please post it or send it to me at [stefanmgolas@gmail.com](mailto:stefanmgolas@gmail.com)? Thanks

---

## [Reply #35] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-12T14:31:27.360Z*

I can assist, but please note that the library version you use is dependent on the revision number of the modules. I uploaded both to the shared folder [here](https://download.hamiltonsupport.com/wl/?id=3EAMPQFVMhqHWoDTnOWPF8rk3HYLyHIs).

[![Hamilton_ApH_compatibility](images/40_001_97f840cb9ad049cb0f5931c36907dda22f3edace_2_690x276.png)

Hamilton\_ApH\_compatibility1030×412 126 KB](images/40_001_97f840cb9ad049cb0f5931c36907dda22f3edace_2_690x276.png "Hamilton_ApH_compatibility")

---

## [Reply #36] Stefan Golas (@Stefan)
*Posted: 2022-09-12T14:46:54.574Z*

Thank you!

---

## [Reply #37] Samuel Mohler (@smohler)
*Posted: 2022-09-13T18:46:19.395Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) please load Unit Test Framework library mentioned in another thread

---

## [Reply #38] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-13T19:05:17.104Z*

I’m not familiar with that library (perhaps it is a method?), but I will do some digging.

---

## [Reply #39] hoai nguyen (@chips-a-hoai)
*Posted: 2022-09-15T21:12:46.415Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) Is there a library to highlight labware positions with track numbers to help user identify loading positions? I believe it’s similiar to the Visual\_NTR\_Library, but this one is geared more towards plates. Thanks.

---

## [Reply #40] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-15T21:31:38.905Z*

There are a few libraries that may help - hopefully, one of them will suffice for your needs! I have uploaded them [here](https://download.hamiltonsupport.com/wl/?id=x4h9EWHa4fvXuWnMSqAWYy7wWbUseHLt).

- Plate Editor library - displays a 96-well plate to allow well selection
- Visual Plate Stacker Library - similar to the NTR library that shows placement and tracks for stacked labware and helps with sorting input and output stack sequences
- Deck Loading Instructions - smt library that automatically creates custom dialogs showing placement of carriers/labware
- HSL Deck Visualize - default library that comes with VENUS to highlight labware in the run control deck view during runtime

---

## [Reply #41] hoai nguyen (@chips-a-hoai)
*Posted: 2022-09-16T00:23:55.555Z*

Thank you Eric

---

## [Reply #42] Li (@Automation)
*Posted: 2022-09-21T22:43:53.851Z*

[@WilliamCham\_Hamilton](/u/williamcham_hamilton) [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) Can Hamilton share methods and liquid classes for some commonly used applications and reagent kits?

---

## [Reply #43] hoai nguyen (@chips-a-hoai)
*Posted: 2022-09-22T04:53:15.670Z*

you can create submethods.

---

## [Reply #44] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-22T13:08:15.248Z*

I’ll work on preparing and compiling some example methods and liquid classes to share. I really appreciate everyone’s feedback and engagement on this forum. Given the activity, I’m working on allocating additional support resources to keep up with the demand! Please allow me some time to get that situated - my goal is to provide you all with expert support and quality materials.

For application-specific methods, I recommend contacting your local account manager and support team. Our platforms allow for a great deal of customization so a solution developed on one configuration may not match your setup. We do have our standardized solutions for many applications, but those are often on specific configurations, deck layouts, accessories, etc. Please message me if you’d like me to get in touch with your local team!

---

## [Reply #45] Samuel Mohler (@smohler)
*Posted: 2022-09-22T13:54:12.164Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) don’t spread yourself thin! We love all the support you’re providing and hey as far as the community is concerned Hamilton seems to be the only one invested in this movement so slow clap for ya’ll.

I keep reaching out to other companies to try and get them to provide awesome live support on this forum with no response ![:cry:](https://labautomation.io/images/emoji/twitter/cry.png?v=12 ":cry:")

---

## [Reply #46] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-22T14:21:31.633Z*

Thanks, I greatly appreciate your understanding! Historically, our support team has been dedicated to direct sales support so contributing to a forum like this requires a bit of a pivot. It’s long overdue though and offers so much value. Hamilton wants our systems to be in use and enabling our customers to be increasingly adept and self-sufficient would help us achieve that goal!

---

## [Reply #48] hoai nguyen (@chips-a-hoai)
*Posted: 2022-10-06T15:52:00.893Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) can you add the unique array library? It’s the library where an array of variables is inputed and it removes the duplicate data. Thanks.

---

## [Reply #49] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-10-06T21:34:34.455Z*

[@chips-a-hoai](/u/chips-a-hoai) I am not aware of an HSL library that performs that function as is, but I have performed that functionality with the following example code. This can be re-used functionally through a local submethod or SMT library.

Pass the original array which may contain replicate element values into a submethod (method or SMT) as an in/out array of variables parameter:

[![ArrayDereplicationEx1](images/40_001_aefb0d8c14a40860473c04627332eb8082b102ab.png)

ArrayDereplicationEx1965×492 12.4 KB](images/40_001_aefb0d8c14a40860473c04627332eb8082b102ab.png "ArrayDereplicationEx1")

Use the following logic to parse the array, only retrieve values that are unique, store into a temporary array, and then copy to overwrite the original array to only contain elements of unique values.

[![ArrayDereplicationEx2](images/40_002_67f34baf29865d03258391c9983266f5ccf58fe0.png)

ArrayDereplicationEx2828×437 35.8 KB](images/40_002_67f34baf29865d03258391c9983266f5ccf58fe0.png "ArrayDereplicationEx2")

This uses the ‘ContainsValue’ functions of the Array library which installs with HSLExtensions, linked above, which queries an array as to whether or not any of its elements contain a value. This submethod will yield what you are after.

Hope this helps you!

---

## [Reply #50] Gareth Price (@Gareth)
*Posted: 2022-10-27T14:25:03.769Z*

Hi [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) et al., is there a Hamilton library for YAML encoding/decoding?

---

## [Reply #51] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-10-27T15:05:30.064Z*

No, I am not aware of any library for YAML and haven’t come across such a request previously. Can you provide a context for the need compared to alternatives? Internally, we’ve been using JSON more heavily, but we also have an option for XML.

---

## [Reply #52] Samuel Mohler (@smohler)
*Posted: 2022-10-27T16:02:19.696Z*

YAML is highly more readable and in my experience scientists have a higher chance of being able to write it directly to describe processes given a template.

---

## [Reply #53] hoai nguyen (@chips-a-hoai)
*Posted: 2022-10-27T16:13:09.076Z*

I normally think YAML, JSON, and XML as backend files whereas .csv or excel files are frontend files. All of the scientist I know prefers to see .csv and excel files.

---

## [Reply #54] Gareth Price (@Gareth)
*Posted: 2022-10-27T17:55:04.258Z*

Yeah, it’s basically for backend communication transfer, but your reminder about there being a JSON library would actually solve the same problem. Thanks!

As an aside: are there any docs on creating HSL libraries that rely on .net objects, like HSLJson? I am starting to write more in hsl code, and am thinking of creating a server library for example, but couldn’t really get a good idea of how to actually implement it. A lot of the existing library frameworks use .dlls which hide away some of the implementation…

---

## [Reply #55] Samuel Mohler (@smohler)
*Posted: 2022-10-28T15:06:41.216Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) it looks like the TrackLightHelper library is expecting a namespace file that was not included in the download.

---

## [Reply #56] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-10-28T15:39:41.148Z*

I’m sorry - what issues are you seeing? I’m not seeing any errors when I add the library or run it in simulation (system config has autoload set to available). It’s only one function:

[![image](images/40_001_d5edd054d6a1178f4ac7d57bf699d256b26f7d23.png)

image1103×509 15.7 KB](images/40_001_d5edd054d6a1178f4ac7d57bf699d256b26f7d23.png "image")

List of commands available:

![image](images/40_002_c49377f7477361e379ae68ff7cc8097e7a69d4b1.png)

---

## [Reply #57] Samuel Mohler (@smohler)
*Posted: 2022-10-28T16:04:35.006Z*

My mistake, I thought with the “::” it was expecting a namespace hsl file. I was just looking for the available command inputs. Thanks Eric

---

## [Reply #58] Matt Spaziani (@spazianim)
*Posted: 2022-11-18T22:27:51.488Z*

Hey all! Got a question for the forum. I installed the JSON library and, when using the installer, it urged me to navigate to the Library folder. So I did, but apparently the JSON installer adds files to both the Library and the Bin folders, so when it finished I had two new folders: Library>>Library and Library>>Bin. I deleted the new files and ran the installer again, but now it will not let me pick the location; it keeps installing to the same place. I think this is because it still detects that the JSON library is installed, even if the files are there.

Does anyone know how to completely uninstall a library? I know I can just move the files over, but for the specific project I am working on, it is important that the installation is done correctly. Please let me know if you have a solution to this problem!

---

## [Reply #59] Matt Spaziani (@spazianim)
*Posted: 2022-11-18T22:39:03.907Z*

Okay, never mind! Solved my own problem. In case anyone else runs into this, JSON is different than most of the other Hamilton libraries in that it also installs a program in Windows. So in order to completely remove it so you can repick the location (if necessary), it needs to be uninstalled from Windows settings.

---

## [Reply #60] max (@max)
*Posted: 2022-11-29T18:40:13.275Z*

To all the Hamilton guys out there: is there a library dealing with regular expressions RegEx?  
Cheers  
Max

---

## [Reply #61] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-11-29T19:11:51.174Z*

[@max](/u/max) - We do have a library supporting string match/replacement evaluation via regular expressions available [here](https://download.hamiltonsupport.com/wl/?id=bbReb7WZPkmhVcPKa6y2Q7MtKDjlxl5O).

Regular expression support is a pretty uncommon request, so the library documentation is limited to the function parameters and return values, and assumes the programmer already has a working knowledge of regular expression language.

Hope this helps!

-Nick

---

## [Reply #62] hoai nguyen (@chips-a-hoai)
*Posted: 2022-11-29T19:46:14.650Z*

![](images/40_001_48.png) max:

> To all the Hamilton guys out there: is there a library dealing with regular expressions RegEx?

can you just use a shell command to execute the regex and pipe it to a file?

---

## [Reply #63] Martin (@Martin)
*Posted: 2022-11-30T06:13:55.855Z*

One more venus library question: field service engineers are using an on-deck mettler toledo scale for qualification purposes. Can you share the HSL library used to control and get data from this scale?

Many thanks  
Martin

---

## [Reply #64] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-11-30T13:49:03.235Z*

See [this link](https://download.hamiltonsupport.com/wl/?id=y14N6QB6HBmCwZwTwV8BGzZoNqPuKaQP) for the Mettler WXS HSL Library.

I recommend you also download the Mettler APW Link Weigh Module Software from their website. While it’s not required for the hsl library to work, it is helpful during setup and troubleshooting. In other words, check to make sure the balance connects with the Mettler software first before testing with the hsl library in VENUS.

---

## [Reply #65] max (@max)
*Posted: 2022-11-30T16:07:24.769Z*

Great, that’s what I was looking for!

---

## [Reply #66] max (@max)
*Posted: 2022-11-30T16:09:01.571Z*

I have no idea. The provided lib most likely covers my request, I will give it a try soon

---

## [Reply #67] Ben (@bp11)
*Posted: 2022-11-30T22:22:47.983Z*

Hi [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton), can you upload the newest easyBlood library, version 3.3.1, along with the easyFraction level installer for V1.4.8? Thanks in advance!

---

## [Reply #68] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-11-30T22:37:07.581Z*

I’m not able to post these libraries as they are part of a specific configuration we sell. Please message me separately so we can coordinate with your local support team to set you up with what’s needed.

---

## [Reply #70] Ben (@bp11)
*Posted: 2022-11-30T22:49:08.975Z*

Messaged you separately. Thank you for the quick reply!

---

## [Reply #71] William Eborall (@WillEb)
*Posted: 2022-12-20T11:41:50.659Z*

Getting Windows Registry values.

Hi Everyone - a while ago I ran into an issue when trying to retrieve a value from the Windows registry using the GetRegistryValue function of the HSLExtensions::Windows library. I found that as Venus runs as an x86 application it can only query registry values in the x86 sections of the registry. I needed to access one from the 64 bit section.

Therefore I wrote a submethod library with a PowerShell helper script which is able to retrieve a value from anywhere in the registry. I’ve uploaded it to the User Created Content section [here](https://download.hamiltonsupport.com/wl/?id=SHSacPZ57a4frXKDKAY8F3UxVB7E8h3j&path=GetRegistryValue_V001.pkg&mode=grid&download=1) in case it’s of use to anyone else.

Requirements:

- HSLFileDirectoryLib and ASWStandard libraries must be installed
- The method calling the function must be present in the default methods folder or a subfolder there of
- If running on Windows 7, Microsoft Windows Management Framework 4.0 (KB2819745) must be installed

---

## [Reply #72] hoai nguyen (@chips-a-hoai)
*Posted: 2023-01-26T17:31:44.669Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) can you upload the most recent library for the IDL Scanner for scanning plates/tubes on carriers? Thanks.

---

## [Reply #73] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-01-26T17:57:58.734Z*

[@chips-a-hoai](/u/chips-a-hoai) - I am assuming you are referring to the VANTAGE IDL Tools SMT. The most recent pkg version is linked [here.](https://download.hamiltonsupport.com/wl/?id=sskEoStn9zTt8ManDqE6CxeWukxPwTqe)

Keep in mind this a custom library that is not officially released and managed with VENUS on VANTAGE, so potential support may be limited.

If you have a previous version of IDL tools on your install, be sure to delete the following folder before importing.

C:\Program Files (x86)\HAMILTON\Library\Vantage Tools

-Nick

---

## [Reply #74] hoai nguyen (@chips-a-hoai)
*Posted: 2023-01-26T18:58:06.636Z*

Thanks Nick. Are there plans for an officially released version? I was looking through it and it seems like some of the code is disabled. Wasn’t sure if I should enable it or what enabling it would mean.

---

## [Reply #75] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-01-26T21:02:19.821Z*

The officially managed and maintained IDL commands are the ML\_STAR ‘load carrier’ and ‘unload carrier’ commands that install with VENUS/VoV, along with the Smart Steps that use them.

Custom VENUS libraries that are developed and shared as a resource by Hamilton personnel, collaborators and customers are welcome to be used and employed in solutions, but are not subject to internal quality assurance measures, or any official maintenance. There are a ton of custom libraries developed by numerous sources, most of which can be subject to changes by local users for their custom purposes.

In this instance, I would not enable the disabled code. I checked with the author and they confirmed that the disabled code should be ignored or deleted. If you enabled, I would recommend deleting and reimporting.

-Nick

---

## [Reply #76] hoai nguyen (@chips-a-hoai)
*Posted: 2023-01-26T21:30:12.770Z*

Does the barcode scanning feature work on the load carrier? I was under the impression that I had to use the IDL library in order to scan barcodes because of the new Cognex scanner.

---

## [Reply #77] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-01-26T22:05:33.763Z*

If your VANTAGE has a Cognex IDL, all IDL functionality will work as normal using default commands. It would be no different programmatically than the previous style scanner. As such, IDL tools works with both as well, but is not required for Cognex.

-Nick

---

## [Reply #78] Martin (@Martin)
*Posted: 2023-01-27T15:44:40.568Z*

Hi all,  
Is there a library that contains a function to get the full filename of a labware file based on its Labware ID?

---

## [Reply #79] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-01-27T16:34:32.972Z*

[@Martin](/u/martin) - Yes, there is a specific function for this via the [HSLLabwareAccess](https://download.hamiltonsupport.com/wl/?id=Yh8osKCgW9j0k2iGx9PVOtFIRIHXLK7q) library. Note that this library requires an installer, contained in the download link, to be run for all the functions to work properly

The specific function is GetConfigurationFileName. See below for function parameter details. Configuration filename refers to the labware definition file path.

[![image](images/40_001_fd088555aab168a98e43025fddc8505116444182.png)

image712×424 14 KB](images/40_001_fd088555aab168a98e43025fddc8505116444182.png "image")

-Nick

---

## [Reply #80] Martin (@Martin)
*Posted: 2023-01-27T20:27:13.108Z*

Perfect - thats exactly what I was looking for. Thanks a lot!

---

## [Reply #81] Yass (@Yass)
*Posted: 2023-01-31T15:39:19.470Z*

Hi,  
I have a question about sequence sorting librairies. I have the feeling there’s a lot of them, recently I’ve discovered that a Sequence\_V4 exists. But I also have an empty “HSLSeqSortingLib” folder that I don’t remember importing. I wonder if you can share insights about the last available librairies to sort sequences in a worklist ?  
Also, if you have a sequence of source position / source labware / dest position / dest labware and volume, what would be the approach to achieve the best optimization / speed of pipetting ? I’ve done optimizations based on x coordinates and wonder if you have a better idea or insights ?

Thanks

---

## [Reply #82] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-01-31T16:56:04.520Z*

Hi Yass,

Yes, there are many sequence libraries! The SequenceTools\_V4 and its predecessors are submethod libraries that were developed and optimized by field applications specialists over the years. That submethod library has been incorporated and further optimized in the [STAR Tools suite](https://download.hamiltonsupport.com/wl/?id=XoCJWguPY7b9izjKUO524jQ2iRIu7Hbd) of submethod libraries - specifically the STAR Channel Tools smt. Moving forward, I am encouraging the team to contribute to this set of tools as opposed to creating “one-off” libraries and am advocating that these functions be included in future versions of VENUS.

In terms of optimal sorting, yes, I would recommend grouping everything by x ascending and then y descending. If you are hitpicking from multiple plates, then the channels can spread asymmetrically in the y to access all the wells in the same column across plates on the same carrier.

For 8 channel systems, you typically don’t have to worry about access restrictions, but if you have more than 8 channels and/or specialized channels or arms, then you could run into an issue where a specific channel can’t access the position in the y. The Channel Tools smt from the STAR Tools Suite accounts for any access issues - as you can see below, it has more functionality than the SequenceTools\_V4:

[![image](images/40_001_d2341a2f43233dec095fc83a09410c9d6bc993df.png)

image1152×583 29.8 KB](images/40_001_d2341a2f43233dec095fc83a09410c9d6bc993df.png "image")

The HSLSeqSort library was written in HSL and requires an executable to be run to install. The Channel Tools smt has the same functions as this HSL library, but also the additional functionality to check access as well as other commands.

I hope this helps!

-Eric

---

## [Reply #83] Max Gildemeister (@max_gildemeister)
*Posted: 2023-02-08T15:14:05.606Z*

Hello all,

Is there a library/function which can check/output whether there are tips attached to the MPH?

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)

---

## [Reply #84] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-02-08T15:27:35.899Z*

Hi Max,

If you are referring to the MPH96, then there is an existing library function that does this. Located in the STAR\_MPH96\_Tools.smt of the STAR Tools Suite, the function TOOL\_GetTipPresence performs this check.

The link to the library can be found in Eric’s last post on this thread.

[![image](images/40_001_cd244bde4baa52494bc332a22a27d5ae15065147_2_690x248.png)

image1475×531 64.3 KB](images/40_001_cd244bde4baa52494bc332a22a27d5ae15065147_2_690x248.png "image")

-Nick

---

## [Reply #85] Max Gildemeister (@max_gildemeister)
*Posted: 2023-02-08T15:33:24.218Z*

Yeah perfect, that’s what I was looking for.

Thanks!

---

## [Reply #86] Kalpesh Gupta (@Kalpesh)
*Posted: 2023-02-10T15:15:21.092Z*

Hello [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) and [@NickHealy\_Hamilton](/u/nickhealy_hamilton) ,

I try to look at the library link and did not found. can u please point me to that ?

Thanks,  
Kalpesh

---

## [Reply #87] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-02-10T15:21:30.219Z*

[@Kalpesh](/u/kalpesh) - The link is in a post from Eric all the way at the top of this thread.

<https://forums.pylabrobot.org/t/library-downloads/40/10?u=nickhealy_hamilton>

[@Stefan](/u/stefan) - Do you know if there is a way to ‘sticky’ posts like this?

---

## [Reply #88] Stefan Golas (@Stefan)
*Posted: 2023-02-10T15:22:29.136Z*

Yeah I can sticky it, it’s an admin thing. You want the individiual post to be stickied right, not the whole thread?

---

## [Reply #89] Kalpesh Gupta (@Kalpesh)
*Posted: 2023-02-10T15:27:37.411Z*

Hello [@NickHealy\_Hamilton](/u/nickhealy_hamilton)

Thanks for quick response but I am sorry, I do not see the Tool96MPH in that folder.

Thanks,  
Kalpesh

---

## [Reply #90] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-02-10T15:30:11.440Z*

It’s part of the [STAR Tools Suite](https://download.hamiltonsupport.com/wl/?id=XoCJWguPY7b9izjKUO524jQ2iRIu7Hbd).

-Eric

---

## [Reply #91] Kalpesh Gupta (@Kalpesh)
*Posted: 2023-02-10T15:30:30.878Z*

thanks

---

## [Reply #92] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-02-10T15:33:36.692Z*

Thanks Stefan. Just the individual post, anchored to the top of the thread if that is possible.

-Nick

---

## [Reply #93] Stefan Golas (@Stefan)
*Posted: 2023-02-10T16:05:17.727Z*

So, newcomers to the thread always start at the top, and after that you automatically get directed to the first unread post in the thread. I edited Sam’s original post to include the Eric’s post with the links, and also moved that post to a new locked thread so it can be separately visible from the requests themselves.

I can also move more link posts to the new locked thread and sticky that one, so all the Hamilton resources are in one place and won’t get cluttered with replies.

---

## [Reply #94] Ben Thomas (@Bthomas)
*Posted: 2023-04-18T19:15:46.218Z*

Is there a download link for Plate carriers, Im looking for a few Hamilton carrier definitions that don’t seem to exist in Venus.  
Ape\_Carrier  
PLT\_CAR\_L4\_D  
PLT\_CAR\_L5\_DWP

Also if there is some documentation or tips for creating custom carrier definitions that would be greatly appreciated.

Thanks!  
Ben

---

## [Reply #95] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-04-18T20:00:49.761Z*

[@Bthomas](/u/bthomas) - You can find some relevant documentation in the Bin folder of your VENUS installation. For general information on the various types of labware definitions and their parameters, check out the following help document:

<install>\HAMILTON\Bin\HxLabwr3Enu.chm  

[![image](images/40_001_7d2be5d210e7835495dfb9dd793e2fc64f05fae4.png)

image973×283 14.3 KB](images/40_001_7d2be5d210e7835495dfb9dd793e2fc64f05fae4.png "image")

This will provide some context to template (carrier) definitions which will need to be assigned dimension and site data (sites = where a rack nests). Of note for templates is that they typically need to be configured for use for autoload, which requires use of carrier labware properties for loading.

Relevant information regarding labware properties can be found in:

<install>\HAMILTON\Bin\HxGRUCommandEnu.chm  

[![image](images/40_002_ac9e8c57b6e1b2334a7691311e268a56bb404c65_2_517x194.png)

image1495×563 42 KB](images/40_002_ac9e8c57b6e1b2334a7691311e268a56bb404c65_2_517x194.png "image")

For more information, I recommend consulting section 10.2 of the VENUS programmers manual, which can be found in Eric’s downloads post linked below

[Hamilton download material](https://forums.pylabrobot.org/t/library-downloads-links/1052?u=nickhealy_hamilton)

When defining a template for the first time, I recommend using a copy of an existing definition as a starting point.

-Nick

---

## [Reply #96] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-04-18T20:02:44.526Z*

> Ape\_Carrier  
> PLT\_CAR\_L4\_D  
> PLT\_CAR\_L5\_DWP

Regarding the specific definitions you are requesting, do you happen to have complete part numbers on hand? There are different revisions that have been released over the years.

-Nick

---

## [Reply #97] Ben Thomas (@Bthomas)
*Posted: 2023-04-18T20:07:47.283Z*

Thanks Nick, Ill take a look through that documentation

PN: 188039/00  
PN: 6600387-01 D  
PN: 93522-01 G

Ben

---

## [Reply #98] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-04-18T20:43:41.676Z*

[@Bthomas](/u/bthomas) - Eric added the requested 4 and 5 rack carriers to the labware section of the downloads link.

For the MFX baseplate definition, you are best off using the multiflex carrier assistant linked in the GUI and Tools section of the download materials. It uses a drag and drop GUI to add common MFX modules to 4 and 5 site baseplates. For the empty baseplate definition, just use it to create a 5 position carrier with no modules.

[GUI and Tools](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20GUIs%20and%20Tools&mode=grid)

---

## [Reply #99] cbcbcbc (@cbcbcbc)
*Posted: 2023-04-21T17:02:45.356Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) [@NickHealy\_Hamilton](/u/nickhealy_hamilton) Would either of you be able to add APE\_CARRIER to the labware folder?

---

## [Reply #100] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-04-21T17:10:52.444Z*

Can you please provide a part number? I suspect this is the MFX base plate though which you would need the multiflex carrier assistant linked in the GUI and Tools section that Nick mentioned just previously.

---

## [Reply #101] Ben Thomas (@Bthomas)
*Posted: 2023-04-21T19:44:15.291Z*

The P/N for the Ape\_Carrier I have is 188039/00. I used the multiflex assistant tool to add the correct nests and it worked great!

I did run into another part I’m not seeing which is PN: 6603085-01, if you have that by chance that would be awesome.

Thanks!

---

## [Reply #102] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-04-21T19:49:35.112Z*

[@Bthomas](/u/bthomas) - Eric uploaded more tip box related labware definitions earlier today. It includes the carrier tailored for 50uL and 300uL tip boxes.

-Nick

---

## [Reply #103] cbcbcbc (@cbcbcbc)
*Posted: 2023-04-21T20:06:50.863Z*

We also have 188039/00. On that we have two nests, P/Ns 188042/00 and 188049/00

---

## [Reply #104] Isaac G (@isaacguerreiro)
*Posted: 2023-05-04T23:34:19.755Z*

Would like to ask if anyone knows if HSLHttp and HSLJson libraries are compatible with Venus TWO.

---

## [Reply #105] jumboshrimp (@jumboshrimp)
*Posted: 2023-05-05T22:28:11.979Z*

Super helpful. Is anyone aware of a resource with older versions of Hamilton firmware? I know this sounds unconventional, but we would be interested in dialing back to an older version on our Hamilton Vantage.

---

## [Reply #106] Isaac G (@isaacguerreiro)
*Posted: 2023-05-07T20:57:38.474Z*

Hi, [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton). Would be possible to put in there a version of the `HSLHttp` compatible with Windows XP? For some reason, I’m getting an error when trying to open the installer saying `HSLHttp.exe is not a valid win32 application`. I installed `HSLJson` from the Library folder and worked fine.

---

## [Reply #107] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-05-08T13:21:52.659Z*

[@isaacguerreiro](/u/isaacguerreiro) - Those libraries require .NET framework 4.5 to function. I believe the earliest OS that supports installation of 4.5 is Windows 7 SP1.

If you can find installation media for Windows 7, you can reinstall your current VENUS installation and upgrade your .NET framework installation to make HSLHttp and HSLJson compatible.

-Nick

---

## [Reply #108] Luke Witt (@LukeWitt)
*Posted: 2023-05-10T15:51:12.552Z*

Is there a specific library for deck layout validation? I am trying to read the carrier sensor input to warn users if the deck is loaded incorrectly, but I’m having trouble remembering how to access the sensor data in Venus. Any tips would be appreciated!

---

## [Reply #109] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-05-10T21:19:47.185Z*

[@LukeWitt](/u/lukewitt) - Yes, there is.

For STAR you will need to use the ‘CheckCarrierPresence’ library, which was added to the [Hamilton materials share](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FCheckCarrierPresence_V3.pkg&mode=grid) in the libraries folder.

It’s usage is straightforward, only a couple of functions:  
![image](images/40_001_9dd2652f6ebe90fe710daf39afa23dc4d6f46abc.png)

They work by querying carrier status based on deck labware ID (of the template/carrier).  

[![image](images/40_002_1d71487490472634de59f6fe5763eb597d79675d.png)

image922×533 16 KB](images/40_002_1d71487490472634de59f6fe5763eb597d79675d.png "image")

For VANTAGE, you will need to use the IDL tools library linked earlier in this thread. This can also be added to the materials share.

<https://forums.pylabrobot.org/t/library-downloads-requests/40/73?u=nickhealy_hamilton>

This function is sequence based, where it will parse all carriers associated with a sequence of labware, and check all the relevant tracks.

[![image](images/40_003_20ddf39ac49c505f6ee8e22639e9286f5281d7b8.png)

image922×533 19.6 KB](images/40_003_20ddf39ac49c505f6ee8e22639e9286f5281d7b8.png "image")

-Nick

---

## [Reply #110] Luke Witt (@LukeWitt)
*Posted: 2023-05-10T22:05:10.851Z*

Extremely helpful as always, thank you Nick! ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #111] Bailey Randolph (@randob)
*Posted: 2023-05-12T12:16:16.115Z*

![HSL_HamiltonError](images/40_001_f9dab87930ac6cad638f869e117080403ca38272.jpeg)  
Getting this error for the HxWashStation library, would anyone happen to have the installer for this? Or is this something that I need to contact my Hamilton reps for?

Thanks!

---

## [Reply #112] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-05-12T15:44:18.903Z*

[@randob](/u/randob) - Do you have a Hamilton wash station and are experiencing this error in trying to use it? Or do you not have a wash station and are attempting to import and open a method that had one associated?

If it is the latter, you can open the methods hsl file, comment out or delete line 64 (the wash station device assignment). At that point the method will open, but have syntax errors for any lines of code that used a wash station command. If that is the case then those lines can simply be deleted.

-Nick

---

## [Reply #113] Bailey Randolph (@randob)
*Posted: 2023-05-12T15:53:34.890Z*

I will try the latter approach! Thank you.

---

## [Reply #114] Kalpesh Gupta (@Kalpesh)
*Posted: 2023-05-17T02:11:22.763Z*

[@LukeWitt](/u/lukewitt) : let me know if you need any extra help. we have the fully functional library which works from Starlet to starplus

---

## [Reply #115] Yass (@Yass)
*Posted: 2023-07-21T09:32:27.539Z*

Hello, I’m a big fan of the STAR Tools suite. I’m now wondering if the package can be used on a Vantage and imported like that or if you have a specific version for the Vantage. I’m specially looking at the “check plate with two channels” command.

Thanks,

---

## [Reply #116] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-07-21T13:31:55.405Z*

[@Yass](/u/yass) - STAR Tools is actually already compatible with VANTAGE. The library commands that use instrument steps recognize the platform type and act accordingly. The name just wasn’t changed when it was updated to support both platforms in order to maintain compatibility, as it was already in widespread use at that point.

You likely already have it, but just in case - here is the most recent version for convenience:

[STAR Tools](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FSTAR%20Tools%20Demo%20220421.pkg&mode=grid)

-Nick

---

## [Reply #117] Kees (@Kees)
*Posted: 2023-08-02T09:12:10.507Z*

![Capture](images/40_001_a0c42c517f08f51da6f0f79c735a9eeea5a28d31.png)

Is there a download available to fix the font issue as observed after the Microlab in the trace file?  
Apparently this is not in the Venus installation file, and causing some of the symbols (in this case the ‘R’ registered trademark sign) to change to weird looking text.

Thanks!

---

## [Reply #118] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-08-02T12:52:50.576Z*

I’m not aware of this issue. If you open the \*.trc file in Notepad, do you see the same gibberish? If so, then I suspect this is more of a Windows issue and not a specific VENUS issue.

---

## [Reply #119] hoai nguyen (@chips-a-hoai)
*Posted: 2023-08-02T20:40:47.995Z*

I am trying to uninstall Venus 5 so that I can upgrade to Venus 6. Can you upload the uninstaller? Thanks.

---

## [Reply #121] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-08-02T21:18:14.144Z*

You can follow the reinstallation guide [here](https://download.hamiltonsupport.com/wl/?id=H1jkDBhIEVUSBXlfVpiYxNfSoXpRzmgK) for instructions on how to best uninstall. The removal tool is also posted in the shared content linked to earlier in this thread.

Is this for your own PC or a system PC? If for a system PC, then depending on if you are using a STAR or VANTAGE, you may need firmware upgrades as well so it would be best to coordinate with your support team before proceeding with any software upgrade.

---

## [Reply #122] hoai nguyen (@chips-a-hoai)
*Posted: 2023-08-02T21:29:25.408Z*

This is for the system pc. I was told to install the software prior to service being on-site

---

## [Reply #123] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-08-02T21:35:37.182Z*

I’ll follow up with you directly and get some clarification. If this is for a STAR and you are running VENUS 5, then no firmware upgrade is needed. For a VANTAGE, you will need firmware so I would recommend waiting and having Hamilton resources assist.

---

## [Reply #124] Martin (@Martin)
*Posted: 2023-08-09T20:16:14.154Z*

This issue looks very familiar to me. Check your windows region and language settings. Not sure, which one to select, but sure that this is the key.

---

## [Reply #125] Nat (@Nat)
*Posted: 2023-08-25T22:20:28.692Z*

Hi all,

Apologies if this isn’t the right forum but I feel like this question doesn’t warrant its individual posting.

Is there a library that allows me to resort the direction of a sequence from “up/down” to “left/right” and vice versa while giving the resorted sequence a new name?

For context, I am using the Plate Editor library that was provided here and it works wonderfully! My only issue is it automatically sorts the output sequence in “up/down” sorting. Some cases that is fine but in other cases I would like to maintain the “left/right” sorting.

Any help is appreciated like always!

-Nat

---

## [Reply #126] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-08-28T20:40:28.372Z*

Hi [@Nat](/u/nat),

To sort a sequence and return it to a new sequence, I would suggest using the [HSLLabwrAccess library](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FHSLLabwrAccess%20V204.zip&mode=grid&download=1). This library contains several functions for sequence sorting, along with other useful tools.

![image](images/40_001_017079861b6a522b1c3700efc6d11302e25a0d9e.png)

These functions use the sort options available in the Deck Layout in any sequence’s Advanced window, and allow anywhere from one to three sorting parameters to be processed in a single function. Refer to each function’s “Help” file by clicking the yellow question mark (?) in the middle of the parameter window to find more information.

![image](images/40_002_b4a3b2f8622862b2d2d2adc1229ac7e39df59683.png)

Thank you,  
Dan

---

## [Reply #127] Nat (@Nat)
*Posted: 2023-08-29T16:49:02.858Z*

Thank you so much [@DanHartman\_Hamilton](/u/danhartman_hamilton)! This is exactly what I needed and it works well with the 96 plate editor.

-Nat

---

## [Reply #128] hoai nguyen (@chips-a-hoai)
*Posted: 2023-09-15T16:14:47.795Z*

Anyone have know of a library that can add/subtract time/dates?

---

## [Reply #129] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2023-09-15T19:58:18.239Z*

Hi [@chips-a-hoai](/u/chips-a-hoai)

There is a user created library called [HSL Time](https://download.hamiltonsupport.com/wl/?id=TppwQ8B0p29LxHxBGEHqXhH4HgyNR2K3) that has the ability to return the difference in time from two date/time entries. It also has the ability to offset a date/time by a specified amount.

![image](images/40_001_ae883ebe82c701e3f0773a60b74fe50b0aff623d.png)

The author of the library is no longer with Hamilton but the help file that comes with the library is comprehensive.

The GetTimespan function will calculate the differences between two date/times and the GetDateTimeOffset will return the date/time forward or backwards the amount of units specified.

-Brandon

---

## [Reply #130] Nat (@Nat)
*Posted: 2023-09-20T16:19:20.886Z*

Hello,

Is there is library that can split a single sequence into two sequences at a given position? For example, I have a sequence that contains 48 positions and I want to split the sequence into 2 sequences after the 36th position. Meaning that the first 36 positions are set in sequence whereas the remaining 12 position are set into another sequence.

Any help appreciated like always,

-Nat

---

## [Reply #131] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-09-20T18:20:19.845Z*

Hi [@Nat](/u/nat),

Unfortunately, there isn’t a library that splits a sequence. The HSLExtensions Sequence library has a function which Concatenates sequences, so if you started with the two separate sequences then you could use that function to combine them into the one larger one, yielding the three separate sequences.

Alternatively, splitting a sequence could be coded by looping over the larger sequence, and while the Loop Counter is less than or equal to the Target Position, then the Position/Labware IDs could be added into one sequence. Then when the Loop Counter is larger than the Target Position, IDs could be added into a second sequence.

Thank you,  
Dan

---

## [Reply #132] Nat (@Nat)
*Posted: 2023-09-20T20:00:23.235Z*

Hi [@DanHartman\_Hamilton](/u/danhartman_hamilton),

Thank you for the suggestion! I would like to go with the second option since my starting sequence will vary between cases. While I understand the logic for using loops to build the new sequences, what I don’t fully understand is how many loops it will require to a split the large sequence. Are you suggesting that I make one loop that loops over the larger sequence and then, within that loop, I create a loop for each condition? Could you help me understand this better?

Thank you again,

-Nat

---

## [Reply #133] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2023-09-20T20:42:20.827Z*

Hi [@Nat](/u/nat)

You can use one loop to perform this logic with an if/else statement to determine which sequence to deposit the Labware ID and Position ID into. This can be a fixed number loop, or you can loop over a sequence. Below is an example of performing these steps:

[![image](images/40_001_43494c2d9d68084acda20eaabc57e9209ae519d7_2_531x500.png)

image570×536 44.2 KB](images/40_001_43494c2d9d68084acda20eaabc57e9209ae519d7_2_531x500.png "image")

The important part is you need to progress the main sequence within the loop. You can use the loop counter as your index to switch from Target Sequence 1 or 2. Every position below 37 will go into l\_seqSet1, where every position after 36 will go into l\_seqSet2.

---

## [Reply #134] Nat (@Nat)
*Posted: 2023-09-21T21:04:40.220Z*

Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton)

Thank you very much for providing an example as I now have a better understanding of how loops work for splitting sequences ![:slightly_smiling_face:](https://labautomation.io/images/emoji/twitter/slightly_smiling_face.png?v=12 ":slightly_smiling_face:")

---

## [Reply #135] Yass (@Yass)
*Posted: 2023-10-12T09:26:34.122Z*

Hello,

I’ve opened an old Hamilton method on a new computer and I’ve seen that I don’t have the “HSLIni” library (it was used to open and write into a .ini file by keys and values). Do you have its installer somewhere ?

Thank you,

---

## [Reply #136] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-10-12T13:44:32.136Z*

Hi [@Yass](/u/yass),

Here is a [link](https://download.hamiltonsupport.com/wl/?id=cRFJvSJUkptyDCBgxVewHMXoB6OUKWPP) to download the installer for the INIFile Library. Let me know if this is not what you were looking for and I’ll keep digging.

Thank you,  
Dan

---

## [Reply #137] Yass (@Yass)
*Posted: 2023-10-12T15:37:19.457Z*

Thank you so much as usual !

---

## [Reply #138] hoai nguyen (@chips-a-hoai)
*Posted: 2023-10-18T15:20:59.638Z*

What does the INIFile library do?

---

## [Reply #140] Stefan Golas (@Stefan)
*Posted: 2023-11-27T18:31:31.048Z*

I’m running a brand new Venus 6 + Windows 10 system and it seems like the HSLJson library is not working. I’m getting this error:

`2023-11-27 10:21:54.324 SYSTEM : Execute method - error; An error occurred while running Vector. The error description is: C:\Program Files (x86)\Hamilton\Library\HSLJson\HSLJson.hsl(108) : Class not registered (0x23 - 0x2 - 0x39) ,`

Could I get an updated library? Thanks!

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)

---

## [Reply #141] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-11-27T19:03:14.808Z*

Hi [@Stefan](/u/stefan),

We will get a copy of the updated JSON library installer uploaded to the Library Downloads (Links) page, but for now, here is a link to download it: [HSLJson Library v2.0.1 Installer.zip :: Hamilton](https://download.hamiltonsupport.com/wl/?id=vBtXgHqwGjjLLVzXmtPaxyzkIREcPhAX).

There is a .dll in the original installer that causes conflicts with VENUS 6, which is addressed in this new version.

Thank you,  
Dan

---

## [Reply #142] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-11-28T09:48:42.907Z*

I uploaded it to the [Libraries folder](https://download.hamiltonsupport.com/wl/?id=x4h9EWHa4fvXuWnMSqAWYy7wWbUseHLt)!

---

## [Reply #143] Dirk van Essen (@dirkvanessen)
*Posted: 2023-12-02T11:38:03.014Z*

Is there also a Library folder for Tecan items? Or could this be created?

---

## [Reply #144] Stefan Golas (@Stefan)
*Posted: 2023-12-02T17:34:09.048Z*

I’ll make a post for that ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #146] Nikolay (@Nikolay)
*Posted: 2024-01-26T16:20:36.236Z*

Does anybody have files with deck magnets definition to share please?

---

## [Reply #147] Kalpesh Gupta (@Kalpesh)
*Posted: 2024-01-27T04:40:51.760Z*

Which magnet as there are several different deck magnets

---

## [Reply #148] John (@Kastronaut)
*Posted: 2024-01-29T15:50:54.261Z*

[@Nikolay](/u/nikolay) Do you typically use Alpaqua magnets? If so, which ones? [@Kalpesh](/u/kalpesh) is correct as there are numerous deck magents.

---

## [Reply #149] Nikolay (@Nikolay)
*Posted: 2024-01-30T12:49:12.661Z*

[@Kastronaut](/u/kastronaut) [@Kalpesh](/u/kalpesh) - attached please find photos of the magnet , it is indeed Alpaqua A000400 . There’s also another one, but I don’t have a close-up photo of it. If you have labware definition for either of both of them , it would be really helpful.

[![both_magnets.PNG](images/40_001_525df2388710facd2a38e3d951092d813f992e62.jpeg)

both\_magnets.PNG1043×750 91.5 KB](images/40_001_525df2388710facd2a38e3d951092d813f992e62.jpeg "both_magnets.PNG")

[![IMG_2670](images/40_002_b21f92095b031fd89393ec69e63167cb20a28887_2_666x500.jpeg)

IMG\_26701920×1440 255 KB](images/40_002_b21f92095b031fd89393ec69e63167cb20a28887_2_666x500.jpeg "IMG_2670")

  

[![IMG_2669](images/40_003_e6dca1787ea7745435f43cdf15f2a3dde3bb7a7d_2_666x500.jpeg)

IMG\_26691920×1440 337 KB](images/40_003_e6dca1787ea7745435f43cdf15f2a3dde3bb7a7d_2_666x500.jpeg "IMG_2669")

---

## [Reply #150] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-30T13:54:20.047Z*

Hi Nikolay,

I’ve posted a couple of labware definitions for magnets in the [Labware folder](https://download.hamiltonsupport.com/wl/?id=HBKkwRoxBAKOVEl8dfLq65m5ZABzUanf). Included is one for an [Alpaqua magnet](https://download.hamiltonsupport.com/wl/?id=HKV7aXzswylYsmUnHIVqz0gdhcZcJ6wE).

These labware files are \*.tml definitions which are normally reserved for carriers. This is intentional so that you “snap” plates into position on the stand and if any adjustments need to be made, you can modify the magnet position instead of the plate.

Please note that if you’re using a version of VENUS prior to 6, you will need to first drag the \*.tml labware to an empty space on the deck first and then transfer it to a plate site on a carrier. Earlier versions of VENUS would not allow you to directly add a \*.tml to a \*.tml so you’d have to perform this workaround.

I hope this helps!

-Eric

---

## [Reply #151] Nikolay (@Nikolay)
*Posted: 2024-01-31T15:42:14.741Z*

that’s great, thank you [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) !

---

## [Reply #153] Brad  M. (@Brad)
*Posted: 2024-02-15T00:39:39.559Z*

Hi [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton),

Great show at SLAS this year!

Could you please post the latest RabbitMQ library to the libraries folder and any documentation/best practices for implementing RabbitMQ or other message brokers?

Thank you!

---

## [Reply #154] Gareth Price (@Gareth)
*Posted: 2024-02-15T10:12:08.825Z*

Venus now has support for RabbitMQ? ![:open_mouth:](https://labautomation.io/images/emoji/twitter/open_mouth.png?v=12 ":open_mouth:") Is there any info on this for those who couldn’t go to SLAS this year?

---

## [Reply #155] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-02-15T19:56:25.121Z*

See [this link](https://download.hamiltonsupport.com/wl/?id=Jy9wMSRpRBroY66smjD0dLESbuCYVZcP) for the HSL RabbitMQ library which includes a help file. We have some internal guidelines, but give us some time to spruce them up a bit to make them more customer-facing. I’ll update the thread once it’s ready!

---

## [Reply #156] Brad  M. (@Brad)
*Posted: 2024-02-15T20:23:46.625Z*

Thanks a bunch, [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)!

---

## [Reply #157] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-02-16T21:18:02.032Z*

See [this link](https://download.hamiltonsupport.com/wl/?id=9jzcYpqj2tfmKmTPb6YU2MaOvkjP5A1g) for a quick guide on the HSLRabbitMQ library and VENUS. Thanks [@DanHartman\_Hamilton](/u/danhartman_hamilton) for putting it together!

---

## [Reply #158] L001 (@L001)
*Posted: 2024-02-20T15:21:14.979Z*

I am honestly surprised by the extensibility of your codebase

---

## [Reply #159] Cole Ponsi (@cponsi)
*Posted: 2024-02-21T20:50:49.781Z*

Hi all, I am trying to open a set method files sent to us by a collaborator, and Venus gives me an error saying it is unable to locate the “templates\HSLPipetteWizard.hsl” library. We were told that HSLPipetteWizard is a template file that is automatically generated upon installation of Venus. However, I am unable to even locate a “templates” directory within C:\ProgramFiles(x86)\HAMILTON. We are running Venus version 4.5.0; is this version compatible with the template file? If so, would it be possible to get a copy of this file?

Please advise ([@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)?). Thank you!

---

## [Reply #160] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-02-21T21:53:54.788Z*

That library is used for Power Steps. If the exporter of the method had Power Steps enabled in the toolbox, then the library gets associated with the export of the method pkg even if Power Steps aren’t used in the method.

So if no Power Steps are used in the method, when you open it, you can select Remove:

[![image](images/40_001_b3ec594334adda1d8d4e723a5e18c4655bad25a3.png)

image794×526 14.5 KB](images/40_001_b3ec594334adda1d8d4e723a5e18c4655bad25a3.png "image")

If it does use Power Steps, then you will need to install them. [Rev C](https://download.hamiltonsupport.com/wl/?id=adUpSWvSNWdHiwXytvPnLCdINJraQsu4) is compatible with VENUS 4.5.

---

## [Reply #161] Cole Ponsi (@cponsi)
*Posted: 2024-02-23T15:01:41.853Z*

Thank you [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)! This was very helpful!

The image you included was exactly the message I was getting. I analyzed the methods and they do not use Power Steps, so I removed the library as you recommended. This worked and now the methods open without warnings.

---

## [Reply #162] Stefan Golas (@Stefan)
*Posted: 2024-02-26T17:48:58.959Z*

A post was split to a new topic: [Media Fill Module](/t/media-fill-module/3066)

---

## [Reply #163] John (@Kastronaut)
*Posted: 2024-02-26T17:11:38.158Z*

You might want to bump this over to <https://forums.pylabrobot.org/c/hamilton-venus/7> and post generally there for better visibility ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #164] Stefan Golas (@Stefan)
*Posted: 2024-02-26T17:48:03.119Z*

Yes, I’ll move it

---

## [Reply #165] Cole Ponsi (@cponsi)
*Posted: 2024-02-26T18:16:50.964Z*

Thanks, Stefan!

---

## [Reply #166] Bradley Bare (@BirdBare)
*Posted: 2024-02-29T15:34:41.928Z*

Can you share the driver installer for the HamiltonHeaterCooler?

P/N 6603644-01

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)

---

## [Reply #167] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-02-29T20:17:00.326Z*

See [this link](https://download.hamiltonsupport.com/wl/?id=5nJxn11XOCmlDKs6mOGaY0D2sg59WFLN) for the latest HHC driver.

---

## [Reply #168] cbcbcbc (@cbcbcbc)
*Posted: 2024-05-27T17:40:34.720Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) is there a library to get Venus interacting with postgres databases you could share?

---

## [Reply #169] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-05-28T14:09:56.238Z*

Hi [@cbcbcbc](/u/cbcbcbc),

We don’t have any libraries for connecting to specific databases; however, you might be able to connect using the General Steps “File: Open” command. The last file option for “All File Types” has parameters at the bottom of the window for “Command string” and “Connection string” which allow for connecting to and interacting with databases. I can’t guarantee that it will work with Postgres with all or even limited functionality, but this would be the way to go about it.

[![image](images/40_001_9b5275e84ac980e7e8301873f81c2afb8da54ad6.png)

image507×589 12 KB](images/40_001_9b5275e84ac980e7e8301873f81c2afb8da54ad6.png "image")

Connection strings can be found at this site: [PostgreSQL connection strings - ConnectionStrings.com](https://www.connectionstrings.com/postgresql/#google_vignette)

Thank you,  
Dan

---

## [Reply #170] cbcbcbc (@cbcbcbc)
*Posted: 2024-05-28T14:17:19.485Z*

Thanks Dan!

---

## [Reply #171] Nat (@Nat)
*Posted: 2024-07-12T17:53:15.416Z*

Is there is a library/function that removes **specific** positions from a sequence? I ask this because I want to remove positions from a sequence that contains multiple labware IDs (for example, three 96-well plates).

I know there is the **HSLExtensions::Sequence::RemovePositions** function in the HSLExtension library but that requires for the position ID to be converted into integers. That would not be a problem if I use the **ANC::Convert\_Alpha\_Numeric\_to\_Numbers** function from the Alpha Numeric Conversion library but it does not distinguish well positions from different labware (like, A1 from plate1 vs A1 from plate2).

Any help or advice is greatly appreciated,  
Nat

---

## [Reply #172] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-07-15T16:01:56.677Z*

Hi [@Nat](/u/nat),

I created a topic to explain how to go about removing a specified sequence position using default libraries: [Remove Specific Sequence Position](https://labautomation.io/t/remove-specific-sequence-position/4103).

Thank you,  
Dan

---

## [Reply #173] Bradley Bare (@BirdBare)
*Posted: 2024-07-15T16:13:50.957Z*

Is there a library where I can add / remove liquid classes from the liquid class db?

I’d like to make liquid classes on the fly if possible then delete when I am done with them.

---

## [Reply #174] Nat (@Nat)
*Posted: 2024-07-15T16:32:17.933Z*

You can create, manipulate, and delete liquid classes with the LiquidClassLibrary. I installed it from here and it works amazingly.

![](images/40_001_1090_2.png)
[Multi-point mixing while keeping the tip in the well the entire time](https://labautomation.io/t/multi-point-mixing-while-keeping-the-tip-in-the-well-the-entire-time/3682/14) [Hamilton (Venus)](/c/hamilton-venus/7)

> Hi [@Nat](/u/nat) ,
> That Library can be downloaded from the following link:
> [LiquidClassLibrary V1.1.1](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FLiquid%20Class%20Library%2FInstall%20LiquidClassLibrary%20V1.1.1.exe&mode=grid&download=1)

---

## [Reply #175] Yass (@Yass)
*Posted: 2024-07-23T07:53:57.492Z*

Hello,

I wonder if there’s a library available to complete the “Deck Loading Instructions” library. It works wonders, but I’d like to also have a view of the whole deck beforehand. Is there a way to generate it automatically or should we create it with a classical Dialog Box.  
I’m also interested to know if other libraries similar to “Deck Loading Instructions” are out there.

Thanks,

Yass

---

## [Reply #176] Nat (@Nat)
*Posted: 2024-07-23T15:00:21.889Z*

Considering that there is a labware file for the Alpaqua magnet, by any chance, are there any pre-existing labware files for other Alpaqua automation racks like the [5 mL](https://www.alpaqua.com/product/12-position-eppendorf-rack/) and the [50 mL](https://www.alpaqua.com/product/50-ml-tube-rack/) tube racks? Wanted to double check before I make them from scratch.

-Nat

---

## [Reply #177] Logan Riegel (@Lriegel)
*Posted: 2024-08-08T19:58:30.293Z*

Hi Eric,

How would one sort an array without having the array size truncated to 16?

Thank you,  
Logan

---

## [Reply #178] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-08-09T17:21:19.287Z*

Hi [@Lriegel](/u/lriegel) ,

Can you elaborate on this question? Usually sorted arrays equal the number of items that they started with. But are just in a different order.

---

## [Reply #179] Logan Riegel (@Lriegel)
*Posted: 2024-08-12T14:39:37.929Z*

For some reason when I use the sequence + array sort function, it shortens the length of my array. I’m going to follow your solution in the other thread of creating a temp file anyway, so I’m not sure I need to get this sort feature working. Thanks!

---

## [Reply #180] Tom (@TDUB)
*Posted: 2024-08-17T06:30:11.070Z*

Hello, I was hoping to get a copy of the hamilton heater shaker library installer.  
Thanks!

---

## [Reply #181] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-08-17T13:33:45.759Z*

I uploaded it to the [Hamilton Devices Libraries](https://download.hamiltonsupport.com/wl/?id=3EAMPQFVMhqHWoDTnOWPF8rk3HYLyHIs). Enjoy!

---

## [Reply #182] Tom (@TDUB)
*Posted: 2024-08-22T17:29:15.727Z*

Hi Eric, Downloaded and working great! Thanks!

---

## [Reply #183] Tom (@TDUB)
*Posted: 2024-09-11T06:14:20.036Z*

Hello,  
We just started working with the 96-head and I think there may be a library we are missing. The only real controls I can see are in the gold steps, however when I access the 96-head through the power steps there are several additional pipetting options. Can someone point me in the right direction?  
Thanks!

---

## [Reply #184] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-09-11T10:59:54.034Z*

You will need to set the other steps to be visible in the System Configuration Editor. Open the editor and go to the Microlab STAR section and scroll down to Step selection. There is a “…” next to the Commands. Select that and select Set all visible. Please note that commands pertaining to devices that aren’t configured on your system will still be hidden.

[![image](images/40_001_1b7f36a664d84567a5fbae80d29888b18ddef005_2_690x392.png)

image1330×757 110 KB](images/40_001_1b7f36a664d84567a5fbae80d29888b18ddef005_2_690x392.png "image")

---

## [Reply #185] Tom (@TDUB)
*Posted: 2024-09-13T15:31:54.985Z*

Thank you Eric, I went through the steps and I now have more options! Interestingly there is a touch-off option in the power steps but not in the gold or single steps unless I am missing something.

---

## [Reply #186] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-09-13T15:45:47.768Z*

The Touch-off from bottom functionality is only available for the Channels and not the CO-RE 96 head. I see in the Power Steps that there is an option to select it, but I presume that is because Power Steps are shared between Channels, CO-RE 96, and other pipetting devices. I will report this to development as this option should be grayed out if a MPH is selected.

There is a side touch functionality on the dispense, but no touch off from bottom function.

![image](images/40_001_a7cf533970230c330feb58e76be622e859c274dc.png)

---

## [Reply #187] bowlineknot (@bowlineknot)
*Posted: 2024-10-09T22:50:16.154Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) do you have the HSL Pipette Wizard Library?

---

## [Reply #188] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-10-09T23:35:59.561Z*

I didn’t recognize this library at first, but it is the underlying library for Power Steps. Power Steps are included in VENUS 5 and above by default.

More info about Power Steps can be found in the thread below:

![](images/40_001_48.png)
[Power Steps on Venus 4](https://labautomation.io/t/power-steps-on-venus-4/2476) [Hamilton (Venus)](/c/hamilton-venus/7)

> Can anybody help me with how to install power steps on the starlet?
> Thanks

---

## [Reply #189] bowlineknot (@bowlineknot)
*Posted: 2024-10-10T18:51:18.328Z*

Awesome, thanks for the ID! I couldn’t figure out what it was and power steps makes sense. I hardly use power steps.

---

## [Reply #190] Nat (@Nat)
*Posted: 2024-10-18T16:14:36.949Z*

Hello,

I am wondering if there is a similar library to the **STAR Pipetting Tools** that allows me to use tips and pattern offsets for the **MPH\_AspirateFromFixedHeight** and **MPH\_DispenseToFixedHeight**? The default setting for these functions only works when you are stamping with a full 96-head. Any row/column offsets does not work with these function even when you combined it with the **STAR MPH96 Tools** library.

For context, I am trying to do serial dilutions in a 384-well plate where there are some cases where we only do partial plates (like pipetting with 4 rows and whatnot). I would love to use the **STAR Pipetting Tools** library to speed up the process since multiple mixing processes at different heights are involved.

-Nat

---

## [Reply #191] brt110 (@brt110)
*Posted: 2024-11-07T16:33:31.712Z*

Hello, would it be possible to share the Virtual Labware V2 library here? Thank you!

---

## [Reply #192] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-11-07T19:01:14.794Z*

See [this link](https://download.hamiltonsupport.com/wl/?id=o1WYtxiitSQgXNYrjYppMHScAOzP8ZnD) for the Virtual Labware 2 library.

---

## [Reply #193] Tom (@TDUB)
*Posted: 2024-12-04T18:13:03.767Z*

Hello, We just pickup up an LVK kit second-hand. I was wondering if Hamilton makes the LVK software available? We are not a GMP/GLP lab but were hoping to use it to optimize some of our pipetting.

---

## [Reply #194] Christian (@Christian)
*Posted: 2024-12-13T10:14:58.522Z*

Hello everyone,  
Would it be possible to add the QueryAspiratedVolumes library to the shared folder? It was mentioned and linked in [this thread](https://labautomation.io/t/venus-insufficient-liquid-error/4393/4) but is no longer accessible. This library should allow querying the aspirated volume in the channels.

Thank you!

---

## [Reply #195] Neil (@neilson)
*Posted: 2025-01-14T23:40:41.930Z*

Hello, I’m having issues accessing the shared folder mentioned here. It seems the server is refusing requests, is this just me?

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) any insight? Thanks

EDIT: the issue seems to be on my side ![:grimacing:](https://labautomation.io/images/emoji/twitter/grimacing.png?v=12 ":grimacing:")

![](images/40_001_1720_2.png)
[Library Downloads (Links)](https://labautomation.io/t/library-downloads-links/1052) [Hamilton (Venus)](/c/hamilton-venus/7)

> See [this link](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2) for a shared folder I put together. Anything with Hamilton as a prefix are folders containing content from Hamilton.
> I also created a [User Created Content folder](https://download.hamiltonsupport.com/wl/?id=SHSacPZ57a4frXKDKAY8F3UxVB7E8h3j) where anyone can upload files. It may make more sense for that user content section to be hosted on this site and moderated/controlled accordingly.
> For now, I populated the Hamilton area with commonly used material, but if you have any requests, let me know and I will just post what I have to the pertinent section.
> I fi…

---

## [Reply #196] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-01-15T12:58:50.425Z*

It’s working on my end so I’m unsure what the issue is. If others also have problems, please let me know!

In the meantime, if you’re looking for something specific, message me, and I can find another way to get you what you need!

Eric

---

## [Reply #197] Stefan Golas (@Stefan)
*Posted: 2025-01-15T15:20:47.702Z*

What does your browser say when you click on it?

---

## [Reply #198] Neil (@neilson)
*Posted: 2025-01-15T16:53:05.494Z*

I got a ERR\_CONNECTION\_REFUSED message from the server.

The problem seems to be on my end, I think it’s my IP for whatever reason. Works when I use a VPN.

---

## [Reply #199] Martin (@Martin)
*Posted: 2025-01-21T07:20:52.657Z*

Could you please add the HSL library for the Agilent VSpin centrifuge in its current version to the download area?

And also please the HSL library / driver for the Hamilton LabElite DeCapper?

Thanks a lot,  
Martin

---

## [Reply #200] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-01-21T14:15:07.468Z*

I cannot post the drivers for integration of third-party devices such as the Agilent centrifuge, but I have uploaded the Hamilton LabElite Decapper [here](https://download.hamiltonsupport.com/wl/?id=L0KzWaEYrtCz4wgmH8PtpJ5tfAaUsCGt).

---

## [Reply #201] Brad  M. (@Brad)
*Posted: 2025-01-21T23:27:40.904Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) could you please post the official definitions for the CORE II Tip Adapter (6608647-01) in the Labware section of the downloads area? Preferably for all tip types. Thanks!

---

## [Reply #202] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-01-22T14:20:41.192Z*

I uploaded them [here](https://download.hamiltonsupport.com/wl/?id=02Qw7ojkeS7EPNhgyY22OkyYfxAAX0Du)! Most of these are included in VENUS 6 by default - some filtered versions didn’t make it in so I have followed up with the software team to make sure they’re all added in subsequent releases.

---

## [Reply #203] Brad  M. (@Brad)
*Posted: 2025-01-22T16:08:37.104Z*

Thank you, Eric!

---

## [Reply #204] Lianbiao Cheng (@colobe)
*Posted: 2025-02-07T05:17:21.411Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) Do you have HSLVantageLib.hsl Library?  
error 1312: cannot open include file: ‘HSLVantageLib.hsl’

---

## [Reply #205] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-02-07T14:18:38.541Z*

That should be a default library…what version of VENUS or VoV are you using?

---

## [Reply #207] Lianbiao Cheng (@colobe)
*Posted: 2025-02-07T14:40:17.231Z*

![](images/40_001_48.png) colobe:

> I use Venus four. This is a public SubmethodLibrary file. Use for json integration. This library seems like in Venus five Vov for vantage.

I use Venus four. This is a public SubmethodLibrary file. Use for json integration. This library seems like in Venus five Vov for vantage.

---

## [Reply #208] zachary.milot (@zachary.milot)
*Posted: 2025-02-10T19:41:44.866Z*

Hey Will,  
I have an updated version of the **Get Registry Value** library which instead uses the **WScript.Shell ComObject** which is vastly more resource efficient versus powershell and temporary files. This also allows for Venus 6 and Venus 5 interoperability as this ComObject is built into Windows. You can find this updated package [here](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=User%20Created%20Content%2FGetRegistryValues_V2.pkg&mode=grid&download=1).

---

## [Reply #209] William Eborall (@WillEb)
*Posted: 2025-02-12T15:53:00.031Z*

Hi Zachary,  
Thanks for sharing! I’ll give it a try.

---

## [Reply #210] L001 (@L001)
*Posted: 2025-02-14T13:58:09.815Z*

Morning  
This file is being reported as malicious by Crowdstrike and one weird antivirus on virustotal… <https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FHamilton%20HSLHttp%20Library%20Installer%20Version%202.7.zip&mode=grid&download=1>

I know it’s probably a false positive but my company doens’t allow me to use it while the antivirus is flagging as dangerous…any alternative?

---

## [Reply #211] Gareth Price (@Gareth)
*Posted: 2025-02-17T15:46:56.990Z*

There’s lots of companies out there ![:wink:](https://labautomation.io/images/emoji/twitter/wink.png?v=12 ":wink:")

Can you IT dept not scan it with more tools to actually see if it is a false positive or not?

---

## [Reply #212] L001 (@L001)
*Posted: 2025-03-01T22:46:34.047Z*

> There’s lots of companies out there ![:wink:](https://labautomation.io/images/emoji/twitter/wink.png?v=12 ":wink:")  
> Can you IT dept not scan it with more tools to actually see if it is a false positive or not?

Lmao i wish  
many of them has no idea how wetlab operations work… The guy in the mentioned case isn’t even from my state…unfortunately.

Meanwhile we are talking about it interally and we will try to explain like they are 5yo, who knows, someone may listen to us

thanks

---

## [Reply #213] Nat (@Nat)
*Posted: 2025-03-06T20:00:20.143Z*

Hi,

We purchased some QInstruments BioShake that we plan on installing a few of them to our Hamilton STAR instruments, but we were wondering if there’s such a library or driver to connect and control them via Venus?

-Nat

---

## [Reply #214] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-03-06T20:21:30.345Z*

Hi Nat,

I cannot post the drivers for integration of third-party devices such as the QInstruments BioShake. Please reach out to your local sales team - let me know if you need help getting in touch with them.

Thanks,

Eric

---

## [Reply #215] Nat (@Nat)
*Posted: 2025-03-06T20:24:34.807Z*

Hi Eric,

Thank you for the help. I wasn’t sure if the BioShake was compatible with Venus, but now I will reach out to them. ![:slightly_smiling_face:](https://labautomation.io/images/emoji/twitter/slightly_smiling_face.png?v=13 ":slightly_smiling_face:")

---

## [Reply #216] Nat (@Nat)
*Posted: 2025-03-27T21:10:57.753Z*

Hi,

I am not sure if this was asked on the forum before, but could the library/driver for the Hamilton MicroLab CAP system (as well as the user manual) be posted here?

-Nat

---

## [Reply #217] april (@april)
*Posted: 2025-04-26T02:37:46.963Z*

Would it be possible to post the Nimbus HD (8 channel, 2021, CO-RE I) installation software? I bought a used one but it didn’t come with a computer or USB sticks. I’d like to see the system’s configuration and verify the device before looking into getting it serviced and buying a VENUS license. Thank you!

---

## [Reply #218] notsew (@notsew)
*Posted: 2025-05-16T13:38:19.346Z*

Hello! I tried installing the LabElite decapper driver from the link on this forum but the installer fails stating I need to run the easycode|| installer first. I can’t seem to find that installer anywhere. Does anyone know where I can find that? Thanks in advance!

---

## [Reply #219] Christina (@Christina)
*Posted: 2025-05-28T13:21:28.724Z*

Hi [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) for the virtual labware library that you link to here, where is x=0 and y=0? Is it in the right hand, bottom corner? If I wanted the labware to shift in the direction towards 0,0, would my x and y in this instance be a negative number?  

[![Virtual library](images/40_001_de21e1223e85ca5e69caaf6dbbf9017fb48f4390_2_690x334.jpeg)

Virtual library826×400 35.3 KB](images/40_001_de21e1223e85ca5e69caaf6dbbf9017fb48f4390_2_690x334.jpeg "Virtual library")

---

## [Reply #220] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-05-28T13:34:14.176Z*

Hi Christina,

It’s relative to the labware’s current location, not relative to the system’s 0,0,0 origin.

So if you have the following labware’s coordinates set as:  

[![image](images/40_001_a020cac018de53aca5dd320caf7ffe89525137af.png)

image629×334 12.9 KB](images/40_001_a020cac018de53aca5dd320caf7ffe89525137af.png "image")

And then you used the VirtualLabware command above with 9mm increase in X and Y, then the X coordinate would be shifted to 127.00 and 155.00.

I hope that helps!

Thanks,

Eric

---

## [Reply #221] Christina (@Christina)
*Posted: 2025-05-28T13:41:58.561Z*

Great, thanks for the quick answer and that makes perfect sense. I think the word “Delta” was throwing me off in the i\_xDelta, i\_yDelta.

---

## [Reply #222] Galen Miller (@galen.w.miller)
*Posted: 2025-06-06T23:01:54.044Z*

Hi Nick,  
I am having an issue getting my If, Else to allow me to use BOOLEON::TRUE, it declares that it is not a number when I run the program. Is there a trick to accessing the BOOLEON features?

---

## [Reply #223] charliezhang (@charliezhang)
*Posted: 2025-06-10T22:04:04.296Z*

Hi all,  
I am totally new to Hamilton and this forum. But I did learn a quite lot from this forum. Thank you for all people posting their experience and answers.  
I am trying to download a deck loading instruction library but I realized I don’t have access to this website (“[download.hamiltonsupport.com](http://download.hamiltonsupport.com)”). Anyone could help me figure out how to obtain the access? Thank you!

---

## [Reply #224] l (@Not-So-EasyBlood)
*Posted: 2025-06-11T18:13:45.455Z*

It looks like they might have taken down that page with the downloads

---

## [Reply #225] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-06-11T20:29:18.807Z*

Hi All,

We are aware of the download link being down. We are working to get it back up and running and will post an update when it has been restored. We apologize for the inconvenience.

---

## [Reply #226] InnerKK (@InnerKK)
*Posted: 2025-06-19T18:41:19.346Z*

Hi, sorry if this was already addressed earlier but I couldn’t find it anywhere. I’m looking for the library definitions for the alpaqua 96 magnetic rack. I saw the original post for it and clicked on the link, but it said the file was no longer available. Thanks in advance!

---

## [Reply #227] colin wehrhan (@cwehrhan)
*Posted: 2025-06-19T20:49:07.633Z*

Hey Brandon, any chance this will be back up anytime soon?

Really wanting to get a copy of:  
Plate Editor Library

Thanks,  
Colin

Edit: got the library from a Hamilton representative via email

---

## [Reply #228] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-06-20T12:39:51.860Z*

Hi Colin and all,

We’re actively working on the recovery. All files were recovered and now we’re trying to recover the shared links which is taking some time. I don’t have an estimate for when this will be done, but I am eager to resolve it as soon as possible.

Thank you,

Eric

---

## [Reply #229] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-06-23T21:21:07.389Z*

Update - the files and many of the links have been recovered. Unfortunately, some links may not work - particularly those made from October 2024 onwards. We will try to identify those and set up redirects, but most of the files can be found browsing through the repository [here](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2).

Our file share host is working on how to prevent this from happening again - our apologies for the inconvenience!

Thank you,

Eric

---

## [Reply #230] pud (@pud)
*Posted: 2025-09-18T19:27:13.909Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) would you be able to share the HHC library?

---

## [Reply #231] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-09-19T14:26:19.772Z*

Uploaded [here](https://download.hamiltonsupport.com/wl/?id=ppqY0klJATu9Voqn1G6KLvu5BM3hl8kI) to the Hamilton Device Libraries folder.

---

## [Reply #232] pud (@pud)
*Posted: 2025-09-19T17:43:46.283Z*

Thank you so much!

---

## [Reply #233] Kalpesh Gupta (@Kalpesh)
*Posted: 2025-09-30T15:52:24.613Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) : can we get Venus 6.3 and its API document?

---

## [Reply #234] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-09-30T18:12:29.435Z*

Hi Kalpesh,

Please reach out to your local sales and support team for a copy of the 6.3.2 software.

For all API inquiries and materials, please visit our [API Developer Site](https://www.hamiltoncompany.com/hamilton-api?srsltid=AfmBOoqKfJXngks_JeTMBGixsGME8_c-IfNlNIJYxFKqq3VxNAXDyiI1). Access to the portal provides the guides and a forum to ask questions.

Best regards,

Eric

---

## [Reply #235] Mark Byrne (@mnb18)
*Posted: 2025-11-25T23:51:27.148Z*

Hi everyone,  
2 questions…

I have some Sky Frames coming in, the user guide states that module specific sub-methods are needed to control these. Does anyone know which sub-methods the manual is referring to? Also does anyone have any experience using these?

While testing an NGSStar hamilton provided method a user prompt popped up referencing a tool called “NEW NGS Set Up V2.4.med” i looked everywhere for it but I can not find it ( the prompt points me to the C:\Program Files (x86)\Hamilton\NGSStar… but its not in there. It sounds really interesting and would love to try it out. Does anyone know where to get it?

Thank you so much in advance!

---
