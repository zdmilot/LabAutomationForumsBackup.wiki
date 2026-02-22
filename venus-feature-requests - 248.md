# Venus feature requests

- **Topic URL:** https://labautomation.io/t/venus-feature-requests/248
- **Topic ID:** 248
- **Total Posts:** 85

---

## [Question #1] Sandor (@Sandor)
*Posted: 2022-09-05T13:20:17.587Z*

Hey,

I would like to use this thread for listing some feature requests. Any further ideas, I will add it to this list.

Currently tested Hamilton Method Editor version: 4.6.0.8061 with Venus-on-Vantage (VoV)  
Date: 05.09.22

1. “Microlab STAR Smart Steps” → “1000µL Channel Pipette - …”: Modifying the aspirate and dispense parameters from static to dynamic. It would be helpful to use variables here. In general: making all such text fields variable.
2. Find & Replace for variables. It’s very laborious to change the name of a variable and then go through each step to change it respectively. A “find & replace” feature would save a lot of time.
3. Making “HSL Code” snippets/expressions more dynamic. I.e., declaration and initialization of variables/arrays, indexing of arrays. In general: anything closer to the native HSL/C/C++ syntax.
4. Undoing (Ctrl + Z) and if possible redoing (Ctrl + Y)
5. Deletion of unused variables. Variables can quickly pile up in the variables window. Manually going through all unused variables is very laborious.
6. Option to specify the mixing volume, not absolutely but relatively to the filling volume (estimated by LLD and the well geometry). E.g., instead of “100 µL” mixing volume, “0.5” mixing volume (i.e., 50% of the estimated filling volume).
7. Aliquot but with dynamic instead of static volumes. E.g. target well A01: 100 µL, target well A02: 200 µL, etc.
8. Getting rid of “error hiding” problems. E.g., analogous to 7., if you use variable (instead of static) volumes coming from an array in a “Microlab STAR Smart Steps” → “1000µL Channel Pipette - Aliquot” step, this step is ignored during simulation. No error shows up.
9. Nice-to-have: Debugging (“set trace”) such as in Instinct V
10. Similarly to the labware teaching procedure, customly instructing the 1000 µL channels, iSWAP, 96-Head or CO-RE Gripper to move to a target location. E.g., well H05 at bottom rel. distance 2 mm w/ channel 5. Ideally while specifying the movement speed to prevent collisions.
11. Realistic collision detection and prevention
12. Nice-to-have: Option to aspirate/dispense custom volumes of air without having to use dummy sequences
13. Nice-to-have: Simulator showing liquid levels in all cavities
14. Option to find text inside the trace view (Ctrl + F)
15. Option to accelerate the simulation even more and option to skip the visual simulation and just show the traces

I’m hopeful that Hamilton will have a look and eventually implement some of these. Thanks in advance for listening to us.

---

## [Reply #2] Brad  M. (@Brad)
*Posted: 2022-09-05T19:31:56.806Z*

Off the top of my head, here are a few:

1. Tip reloading built into the standard Tip Counting library (this whole library could use a refresh)
2. Autoload homes at the far right track after init. Why is is still blocking tracks 1-5 after init? Doesn’t it want to go home? Is it too good for its home?
3. Trace Grouping notes as comments just like the Trace Comment checkbox
4. Versioning or version numbers of methods
5. Echo [@Sandor](/u/sandor)’s call for undo
6. Stretch Goal: Pipetting movement templates that re reminiscent of Biomek where we have complete control of all the pipettor actions during the step
7. Scheduler refresh

I’ll add more as they come to me.

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-06T13:56:44.223Z*

Hi all,

Greatly appreciate all the feedback and I encourage all to submit more to this thread. I am sharing the forum posts with Hamilton product management. We are actively working on substantial revisions to the VENUS software - hope to have more of a significant update by SLAS 2023 for our first phase and beyond. I think it would be great to use this forum to also share such updates and confirm what feedback will be incorporated and when.

-Eric

---

## [Reply #4] hoai nguyen (@chips-a-hoai)
*Posted: 2022-09-06T14:16:22.569Z*

What I’d like to see are improvement to error handling/recovery options. E.g. after the instrument crashes, be able to click back multiple steps in order to recover during runtime or make it possible to switch between simulation/real-time midway through a run.

---

## [Reply #6] Stefan Golas (@Stefan)
*Posted: 2022-09-06T14:29:28.656Z*

Did you see this post? Error recovery such as what you’re describing is very easy in PyHamilton

<https://forums.pylabrobot.org/t/error-recovery-script-example/252>

I’d be more than happy to get on a group call and explain exactly how to implement any of these feature requests in PyHamilton

---

## [Reply #7] Samuel Mohler (@smohler)
*Posted: 2022-09-06T15:09:23.317Z*

1. The ability to run command-line scripts with arguments.
2. A VENUS work-list that is well documented such that web-applets can produce such a file. This is inspired by this very mysterious dead function in the ML\_STAR library called `HSLML_STAR::ExecuteWorklist` that is expecting a *“Gemini Worklist File Schema”*. When you click help, no explanation is given on this schema except a screenshot of worksheet from a 91’ Excel spreadsheet.
3. Example based documentation in the help docs
4. YAML Library
5. Allow recursion in function calls
6. Define labware using a well-defined JSON schema.
7. Autoload reads barcodes for empty plate carriers and records observed barcodes and the positions plates were found in.
8. Create sequences at run time and not have to have empty sequences in a deck layout file a priori to hit SequenceCopy a bunch of times.
9. **Error *in simulation* if an arm attempts to access tracks it can’t access in real life** ![:angry:](https://labautomation.io/images/emoji/twitter/angry.png?v=12 ":angry:")

---

## [Reply #8] Me (@luisvillaautomata)
*Posted: 2022-09-06T20:08:32.269Z*

![](images/248_001_1250_2.png) smohler:

> inspired by this very mysterious dead function

Spooky ![:ghost:](https://labautomation.io/images/emoji/twitter/ghost.png?v=12 ":ghost:")

---

## [Reply #9] hoai nguyen (@chips-a-hoai)
*Posted: 2022-09-20T20:17:30.888Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)  
Would be great if we can have tip type and dispense mode accept a variable.

---

## [Reply #10] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2022-09-20T20:23:39.011Z*

Hi [@chips-a-hoai](/u/chips-a-hoai),

Those fields are optional and only for manually selecting a liquid class. If you use a variable for the liquid class name it will determine that information strictly from the liquid class.

Edit: To further clarify, these fields are filtering options, so they are used to drill down to a specific liquid class rather than displaying all possible liquid classes to the user. Therefore they are not used in processing, all information comes from the liquid class name itself.

~William

---

## [Reply #11] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-20T20:32:54.624Z*

The tip type and dispense mode drop-downs are just filters for the Liquid class input so they can’t accept variables. However, you can put a variable into the Liquid class input that uses any tip type or dispense mode which bypasses or overrules whatever is set in the filters.

![LiquidClassVariableInput](images/248_001_661f0826aa6fdd30ccc706e689af6f2c9be637eb.png)

So you can leave the filters as the default and assign different liquid classes representing different tip sizes, modes, etc. Just be sure you use the right tip size sequence and volume range, which can also be set as variables! ![:wink:](https://labautomation.io/images/emoji/twitter/wink.png?v=12 ":wink:")

---

## [Reply #12] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-20T20:33:36.608Z*

Will beat me to it, but I included a picture so can I get partial credit???

---

## [Reply #13] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2022-09-20T20:36:38.096Z*

The time it took you to take a screenshot was your downfall.

---

## [Reply #14] hoai nguyen (@chips-a-hoai)
*Posted: 2022-09-20T20:56:09.686Z*

Thank you. My mind is blown.

---

## [Reply #15] Joetta Hitchcock (@mojo)
*Posted: 2022-09-21T14:20:38.526Z*

Another vote for native recovery functionality following a crash…and an UNDO button in Method Editor!

---

## [Reply #16] Benjamin Wohl (@benjaminwohl)
*Posted: 2022-09-21T15:16:52.313Z*

Just a few things from the top of my mind ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

- A good library for loading dialogs. I haven’t seen any solution that really convinced me. Key is that it should be visual and show all relevant information in a clean way. Instinct had some good ideas in this regard, but was way to cluttered. Maybe a way to add information to a 3D view deck layout.
- Ability to dynamically generate custom dialogs. In its most simple form an import function for XAML files could already help.
- Allow expressions in all input fields
- Some basic code highlighting for HSL code blocks
- New logging system to replace trace files. Something thats is more searchable and can be filtered. A bit like what Instinct had, but I wasn’t a huge fan of the visuals
- Just overall better documentation. There are so many things that are so badly (or not at all) documented…
- Teach multiple positions in one go, without having to put down the tip first
- When you click OK during teaching, transfer the value directly to the dialog and not only after the tip was returned

---

## [Reply #17] Martin (@Martin)
*Posted: 2022-09-21T19:43:34.973Z*

One more vote for the UNDO function in the method editor.

Maybe there is a way to include more validation options into user dialogs, e.g. a sum of two fields must be <= 96 or entry must follow a defined RegEx. Currently, the dialog must be placed into a loop together with those checks, resulting in a short disappearence of the dialog window.

and an **easy** way to include functionality written in other languages like C# or C++, e.g. provided as .dll would be nice.

---

## [Reply #18] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2022-09-21T22:52:43.888Z*

Hi all,

I just wanted to touch on a few items mentioned here to see if these features were just not well known or if they are simply lacking for your needs:

- It would be helpful if we had more details on the definition of a “native recovery” [@mojo](/u/mojo) - any additional information you can supply would be great.
- Custom Dialogs already let you export/import them as XAML files for editing and re-import. Unfortunately you cannot attach back-end code (e.g. C#) to the dialogs as you would a WPF project, but if it’s strictly XAML, take a look at the Import/Export functions in the Custom Dialog UI (top left when editing a dialog). Now, if you wanted to generate/import these dynamically at runtime (rather than set one up in the Method) then that is not a current feature.
- [@benjaminwohl](/u/benjaminwohl) have you tried all of the Visual libraries [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) posted here in the past few days? A number of them are very similar to what you described, but if they fall short, understanding what they lack would help in improving them.
- Custom Dialog text input fields support RegEx. You can use some of the defaults or type in the expression yourself. Please let me know if you would like additional information.
- Some examples of poorly documented components would be helpful. Perhaps the Help file isn’t as easily accessible or the contents are insufficient - knowing more details as to what makes them badly documented would help us improve them!

If these items informed you of a feature you were unaware of that fits your needs, great, but otherwise if you can provide additional feedback on why they did not meet your needs, that would be greatly appreciated.

Thank you.

~William

---

## [Reply #19] Joetta Hitchcock (@mojo)
*Posted: 2022-09-22T15:30:06.416Z*

![](images/248_001_48.png) benjaminwohl:

> Teach multiple positions in one go, without having to put down the tip first

This is a good one.

[@WilliamCham\_Hamilton](/u/williamcham_hamilton) I was referring to a “recover” option during run time, so that any runs that abort can be restarted from the point at which they left off. For instance, remembering variable assignments from the last run, or that x plate was moved to y position, without having to build workarounds into the method.

---

## [Reply #20] Gareth Price (@Gareth)
*Posted: 2022-09-23T09:09:48.434Z*

Hi,

This is a great thread, and the fact that employees from Hamilton are here and taking on board these requests is absolultely amazing. It is very much appreciated. Thank you.

I have a couple of suggestions that would enable better testing of methods:

1. Parameterised method runs: as I’ve asked on a different topic, it would be nice to be able to parameterise inputs into a method when using hxrun.exe. This would help with automated testing etc. I understand that there are often workarounds but these aren’t optimal.
2. Containerised + commandline/headless venus: for testing, it would be nice to have a containerised version (like docker) which is truly headless. In combination with the above, inputs normally given through dialog boxes can be instead passed through parameters which means dialogs can be suppressed.

Some other suggestions:

3. Better documentation of HSL: it would be nice to have documentation regarding Hx\* objects etc.
4. Better integration for and First-party version control: Generated HSL files have comments for each step with the appropriate line numbers in the method file. If a step is inserted in the method file near the top, every comment in the hsl file for the steps below it also change, which throw off diffs. It is also impossible at the moment to merge method files. If this can be improved, that would be fantastic. Furthermore, if there is first-party integration with git/svn (git if possible), then that would improve version handling etc.

I am sure I will think of more but these are a few for now!

---

## [Reply #21] bowlineknot (@bowlineknot)
*Posted: 2022-09-23T16:24:18.436Z*

Better compatibility with high resolution screens. I increasingly see 2k, UHD, and 4k screens being used in the office and lab. Personally when I do simulation testing with a UHD screen laptop the timer popups don’t show up.  
I am aware of the published Windows 10 Menu Scaling Correction solution from Hamilton, and it helps resolve the timer issue but I am left with tiny icons/buttons in Venus even with Large Buttons setting enabled.

---

## [Reply #22] JF (@oldwhpsian)
*Posted: 2022-09-28T14:58:59.320Z*

One quality of life change that I would love would be options for colour schemes, even if it’s just a single “Dark Mode”. Staring at blinding white screens is not how I like to spend my time! I currently get around this by inverting colours in the Control Panel, but I think that having that flexibility within Venus itself would be awesome ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #23] LordNorm (@LordNorm)
*Posted: 2022-09-28T15:29:17.512Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) do you have a list of what’s currently planned for development with the new version of Venus? Would be nice to see what’s coming so that developers can plan accordingly (and not make redundant requests/slave away at building something ourselves if it will be available ~6 months from now ![:laughing:](https://labautomation.io/images/emoji/twitter/laughing.png?v=12 ":laughing:"))

---

## [Reply #24] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-28T16:11:04.824Z*

I have our internal specifications document, but I think R&D and Product Management would be very upset with me if I shared that! ![:wink:](https://labautomation.io/images/emoji/twitter/wink.png?v=12 ":wink:")

What I can say is that we are making a considerable effort and investment in VENUS and the development will be split into multiple release phases. The first phase will focus on modernizing the interface and including formal support for the VANTAGE so we no longer have a separate VoV plugin. The goal is for that release to occur by SLAS 2023 where we will also have a tutorial and provide more insight on the roadmap for our software.

Until then, I wouldn’t hold off on developing new tools as needed for your applications. The software will be backwards compatible so whatever you develop should still be applicable. If there are libraries or functions that you need, please ask in the [VENUS Library Downloads thread](https://forums.pylabrobot.org/t/library-downloads/40/46).

Since joining the forum, I have been providing all the feedback to our internal teams at Hamilton. I greatly appreciate everyone’s expert insight into what is needed to improve our solutions and will work to make sure your voices are heard! Many of the suggestions mirror requests that the Hamilton applications team has been wanting as well so it is encouraging to see agreement amongst the VENUS users out there.

---

## [Reply #25] Gareth Price (@Gareth)
*Posted: 2022-10-04T15:52:44.171Z*

I’ve come up with a few more!

5. Breakpoints + debug: would be useful to halt a method at a certain line and be able to inspect current variables etc.
6. Programmatic exposure to settings: a lot of the settings for venus are performed in the config window, but it would be useful to allow configuration using an open format (JSON, YAML) to allow easier on-device configuration.
7. SILA: an open standard for device communication. IMO it would be great to have all instruments and robot connected by this.

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton), if you need more information on any of my suggestions, I’m very happy to have a chat.

---

## [Reply #26] max (@max)
*Posted: 2022-10-05T23:22:41.514Z*

Providing SILA World indeed be great!

---

## [Reply #27] Yass (@Yass)
*Posted: 2022-10-06T12:05:56.859Z*

Hi,  
Thank you so much for this post and the forum in general. I’m so glad to see many other engineers working on lab automation and all that common knowledge in one place.

Here are some suggestions for features :  
1- Better transfer of deck layouts between VoV and STAR (HxTypeConverter doesn’t propose VoV)  
2- Ability to create C#/VB.net scripts and interpret them (like Biosero GBG is doing).  
3- Get a more polished scheduler, right now changing the timings by a second can change dramatically the scheduling. It’d be nice to simulate that in DOE fashion.  
4- CTRL+Z has been mentioned, but the ability to do it on deck layout too would be needed. Many mistakes have been made by moving a plate inadvertently…  
5- Ability to create zones on the deck for the robot to control collision (like setting a plate washer and avoiding the 384 head to hit it during run time).  
6- On STAR : Create a mode where the robot goes slower when we are developing on it with open doors (for machine risk directive) like vantage.  
7- Specific to French users : Get a library or something that allows to switch “culture” in the code like in .Net. For instance in France a comma is the decimal delimiter and in US it’s in a dot. That leads to a lot of time lost for international teams.  
8- Allow nested user error handling and better support it : idea being to do a sort of nested try/catch.  
9- Allow complete c#/xaml integration with dialog boxes (right now the xaml is pretty limited). It will answer a lot of needs around dialog boxes and leave it open for users to program.  
10- Restarting a process from a certain step in the method. I know there’s workarounds but having a built-in solution would be huge. Even for security reasons in Europe (machine directive).  
11- Documentation about registry keys: for example, the GetWorfklowDuration library is using a registry key and unless I’m mistaken there’s no way to know it without being part of Hamilton.

Let me know if you want more explanation on any item, thanks again for the great post.

Yassine

---

## [Reply #28] Gareth Price (@Gareth)
*Posted: 2022-11-18T10:14:43.885Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton), not sure if you’re still looking for requests, but on my point 4 above, regarding source control, would there be a way of either having .med files (and others) not be binary? As in, could Venus read and interpret the .hsl files directly rather than using an intermediate binary file? Or, at least, have a converter we can use (which runs on linux too so we can use it in continuous integration (CI) tests/github actions? That would be amazing.

---

## [Reply #29] Simon Pollack (@SRP)
*Posted: 2022-11-18T15:13:23.966Z*

You might be able to use HxCfgFilConverter.exe (with the flag “/t”) found within HAMILTON\Bin - with a local git hook to achieve the result you want.

It will convert .med files to ASCII.

---

## [Reply #30] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-11-18T15:19:34.903Z*

The hsl files are what is compiled and parsed during the run control, not the .med file. So, you may be able to track changes to the hsl files after someone makes an update to the method editor?

As for any requests, please continue to submit ideas to this thread. Our product management team is aware of the forum and reviews the content! Thank you for taking the time to contribute!

---

## [Reply #31] max (@max)
*Posted: 2022-11-18T18:20:55.180Z*

[@Gareth](/u/gareth), is there a special reason why you are focused on linux systems regarding CI?

---

## [Reply #32] Gareth Price (@Gareth)
*Posted: 2022-11-22T15:44:10.632Z*

In my experience it is just so smooth to use linux for CI - have you had experience with Windows and CI?

---

## [Reply #33] Gareth Price (@Gareth)
*Posted: 2022-11-22T15:45:11.572Z*

Thanks Eric. We do in fact use the hsl for historic tracked changes, but that’s only unidirectional - it would be great to be able to merge changes back into the hsl/file Venus uses.

---

## [Reply #34] Gareth Price (@Gareth)
*Posted: 2022-11-22T15:45:40.253Z*

![:hushed:](https://labautomation.io/images/emoji/twitter/hushed.png?v=12 ":hushed:") I will look into this, thanks!

---

## [Reply #35] bowlineknot (@bowlineknot)
*Posted: 2022-12-20T19:47:53.317Z*

Hi Eric,

Could we add a feature to change the array type after naming/declaring the array? i.e. if I forget to set the array type as sequences, and used the default array type as variables, I have to delete the line, and the variable name to start over again.

---

## [Reply #36] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-12-20T22:07:53.526Z*

I relayed this to product management. Thanks!

---

## [Reply #37] bdunk17 (@bdunk17)
*Posted: 2023-01-06T04:00:59.922Z*

I got a suggestion for adding labware to the deck. The search labware box is nice but could be better. If user could insert a product number in that box and get results it would be very helpful. It’s much easier to enter/remember a 6 digit number than a 10+digit string with shift characters.

---

## [Reply #38] Kalpesh Gupta (@Kalpesh)
*Posted: 2023-01-12T02:13:16.660Z*

Hello Eric,  
I am really looking forward for Venus 6. There are too many features which are floating as tentative for venus 6 adn looking to see what turns in final version

---

## [Reply #39] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-01-12T16:25:50.120Z*

Hi Kalpesh,  
At SLAS, Hamilton will host a talk that will cover the new features and functions with the next VENUS update. I encourage you to visit our booth and speak directly with our product management team in regards to our future plans.

I will be there as well and would also be happy to discuss! I am encouraged by what I am seeing with an early build and what is planned for the future!

-Eric

---

## [Reply #40] Kalpesh Gupta (@Kalpesh)
*Posted: 2023-01-12T20:37:56.146Z*

I will be there. do u know what time is the talk and where?

---

## [Reply #41] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-01-12T21:09:07.436Z*

Currently, it is scheduled for Monday the 27th at noon. We have some internal meetings leading up to SLAS to go over all of the Hamilton events and activities - I’ll set a reminder to post this info on this forum if that would be helpful!

[![image](images/248_001_81745bf0bff06a1c5b970261c5d990586d02b99f.png)

image1143×414 12.7 KB](images/248_001_81745bf0bff06a1c5b970261c5d990586d02b99f.png "image")

---

## [Reply #42] max (@max)
*Posted: 2023-01-13T07:34:55.989Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton): will there be a stream or video recording for those in good old Europe not able to join?

---

## [Reply #43] hoai nguyen (@chips-a-hoai)
*Posted: 2023-01-13T18:51:01.370Z*

When is Venus 6 scheduled to be released?

---

## [Reply #44] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-01-14T16:09:10.060Z*

I’m not sure as this is likely more up to SLAS, but I will inquire in the lead-up to the show. If not, then I will make a recommendation to marketing that we host a webinar so we can reach a wider audience.

---

## [Reply #45] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-01-14T16:17:44.303Z*

My understanding is that the plan is to release it shortly after SLAS, but that could mean a month or so afterward. There are many variables in play when it comes to software releases so even if there were a firm date, I would be cautiously optimistic.

However, as I mentioned earlier, I did get a copy of an early build and am encouraged by the progress and also the road map for the future.

---

## [Reply #46] Starrif2263 (@Starrif2263)
*Posted: 2023-01-15T13:58:54.293Z*

Hi Eric,  
This not a software request, but an hardware change request. I would like to suggest redesigning the QCG on the Vantage. They have to be resigned for CORE II any way, so now is the time I guess. Overtime, The QCG does not stand straight in its home position and becomes a constant source of error. The channels collide with the QCG because it is not standing vertically. The core grippers in the STAR are nice and secured in their holder. I would like a similar design for the Vantage QCG.  
Thanks,

---

## [Reply #47] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-01-16T13:06:18.381Z*

Thank you for the feedback. Can you please message me separately with your instrument serial number and account info? Issues like this should be reported and managed through our quality process for correction.

---

## [Reply #48] hoai nguyen (@chips-a-hoai)
*Posted: 2023-01-17T17:06:38.482Z*

![](images/248_001_48.png) Starrif2263:

> QCG

What does QCG stand for?

---

## [Reply #49] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-01-17T17:09:54.090Z*

We do like our acronyms and initialisms at Hamilton.

QCG stands for **Q**uad **C**O-RE **G**ripper

It’s the CO-RE Gripper option for the VANTAGE platform. Requires 4 channels instead of 2 due to the linear rails/motors on the VANTAGE.

---

## [Reply #50] bowlineknot (@bowlineknot)
*Posted: 2023-01-20T18:56:11.910Z*

Hi [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)

I believe it was mentioned earlier in the thread that the HSL file was used to track changes by some people, but I would like to see an accessible logfile in Venus software of tracked changes for the deck layout and the method. i.e. xyz labware moved to position xyz, labware teachpoint changed xyz, new labware added, new sequence added/removed, method line added/removed etc. Something like a textfile, or a separate window showing all this would be nice.

Thanks!

---

## [Reply #51] Benjamin Wohl (@benjaminwohl)
*Posted: 2023-03-23T13:29:11.582Z*

A very handy feature for everybody working with systems with different channel numbers could be the following:

- every time the method editor opens a method it traverses the method (and associated submethod libraries) until it finds a pipetting step
- Lookup number of channels used in this step (I think it is safe to assume that all pipetting steps in a method will be configured for the same system)
- If the number of channels differs to the setting in the config editor a dialog is shown asking the user if the config should be updated

This would allow you to quickly switch between editing methods for different systems without having to go into the config editor all the time.

---

## [Reply #52] Benjamin Wohl (@benjaminwohl)
*Posted: 2023-03-24T09:15:53.045Z*

One more small thing.  
When adding images to Custom dialogs the aspect ratio should be maintained.

---

## [Reply #53] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-03-24T12:03:40.288Z*

This is addressed in the new VENUS software along with some other quality-of-life features for custom dialog (option for timeout, alignment tools, etc.)

![image](images/248_001_9ead25e2c35aca33eaaf56b70e6cccc6300101b3.png)

---

## [Reply #54] Benjamin Wohl (@benjaminwohl)
*Posted: 2023-03-24T13:14:17.401Z*

Nice, looking forward to it ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #55] Benjamin Wohl (@benjaminwohl)
*Posted: 2023-03-29T09:06:24.058Z*

I am probably not the first one to suggest this, but just in case…

It would be great if deck sequences update automatically if you change the ID of a labware. (instead of the sequences just being invalid)

---

## [Reply #56] Kalpesh Gupta (@Kalpesh)
*Posted: 2023-03-31T01:28:22.445Z*

i love the timeout. i miss it from old dialog box.

---

## [Reply #57] Bradley Bare (@BirdBare)
*Posted: 2023-06-11T14:57:18.344Z*

This already works. You need to generate the sequence by right clicking the labware then selecting Generate Default Deck Sequence. Now the two are connected. NOTE: only the sequence will change if you update the labware ID, not the other way around.

---

## [Reply #58] Samuel Tomp (@STomp)
*Posted: 2023-06-11T16:31:35.895Z*

Wow, had no idea about this functionality. Sometimes the problem with learning new things is it makes you want to refactor all your methods…

---

## [Reply #59] Kees (@Kees)
*Posted: 2023-07-19T14:55:27.880Z*

Hi Hamilton team,

Do you have any method editor viewer configurations expected for future Venus updates? In Venus 4 the toolbox bar was locked, making sure both the method and layout view were fixed in position. In Venus 5 the layout view was changed (moving labware selection next to deck-layout), practically blocking the full deck viewing options in split window mode. Also both the method view and layout file now shift due to a disappearing toolbox bar when selecting the layout.

Any solution for this or changes planned to allow more flexibility for the view (e.g., view panning for deck-layout)?

---

## [Reply #60] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-07-20T14:59:15.572Z*

The editors are planned to be reworked in future VENUS releases, though there isn’t a set timeline at this point. I can relay your feedback to product management regarding changes to the views. Are there any other particulars you would like me to relay?

Thanks.

-Nick

---

## [Reply #61] Samuel Tomp (@STomp)
*Posted: 2023-07-21T15:52:12.316Z*

Is it possible to pass along an array variable to the liquid class field?

---

## [Reply #62] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-07-21T17:16:27.942Z*

Yes, you can either provide a liquid class as a single element of an array ( to be used by all channels), or you can provide an array of liquid classes where element LCs are applied individually to each channel. The following post provides a more detailed explanation:

<https://forums.pylabrobot.org/t/tip-handling-for-widely-varying-volumes/496/13?u=nickhealy_hamilton>

Thanks.

-Nick

---

## [Reply #63] Kees (@Kees)
*Posted: 2023-07-25T12:15:53.344Z*

Hi Nick,

Thanks for getting back to me. Please also add the change in search box (not sure how this is for Venus6), in Venus5, the search box unfolds all possible labware and only highlights the relevant ones, in which the unfolding icons ‘+’ & ‘-’ are blocked due too lack of space. In contrast to Venus4, which gave the right search results based on input.

Thanks!

---

## [Reply #64] L001 (@L001)
*Posted: 2023-12-22T18:21:58.022Z*

Change the path where TRACE files are written

---

## [Reply #65] Brandon (@Brandon)
*Posted: 2023-12-26T19:35:10.364Z*

For the single step Pipetting steps it is. I actually have this implemented in a method that aspirates and dispenses with multiple different tip types at the same time.

---

## [Reply #66] L001 (@L001)
*Posted: 2023-12-27T19:50:19.351Z*

Allow us to export all liquids used by a specific method in a txt/csv/xls file like this:  
Line | Operation | Liquid  
line 1 | Aspirate | Water…  
line 50 | Aspirate | Serum…

---

## [Reply #67] labrat (@labrat)
*Posted: 2024-01-08T20:14:39.327Z*

Is there anywhere all of the new features in custom dialogs are explained? The programming guide I have has basically zero updates to the dialog section. I can *guess* at some of the features, especially the straightforward ones like aspect ratio, but sometimes the details aren’t what I’d assume so I’d like to make sure.

---

## [Reply #68] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-08T20:23:39.284Z*

The VENUS [version history](https://download.hamiltonsupport.com/#/HOME/Lab%20Automation%20Forums/VENUS%20Version%20History) has a summary of the updates to the Custom Dialog Editor:

- Included Template ‘Hamilton’
- Option to link external image
- Default keep image aspect ratio
- Define control tab index
- Auto-close dialog after timeout
- Multi-select controls
- Align and distribute multiple controls
- Option to set focus to specific control on startup
- Startup dialog window location
- Text input as password (mask input)
- Text input automatic scrollbars
- Use array values as in/out variable for checkboxes and radio buttons

Here’s a slide highlighting some of these new features:  

[![image](images/248_001_1d65ca6e47ee1d00521d22353c6dc74f28049cf0_2_690x388.png)

image1920×1080 452 KB](images/248_001_1d65ca6e47ee1d00521d22353c6dc74f28049cf0_2_690x388.png "image")

---

## [Reply #69] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-10T16:05:40.859Z*

This is technically possible, but it requires modifying the registry so fair warning not to modify other items as there is a risk of messing up the installation!

You can change the directory by going into the Registry Editor and to the following path:

HKEY\_LOCAL\_MACHINE\SOFTWARE\Wow6432Node\Phoenix\Directories\Logfiles​

![image](images/248_001_7b1bbbfd8cb32f01ab568eae62cd642ffb3b9723.png)

Double-click on the (Default) and then edit the path in the following window and select OK:

![image](images/248_002_7a661bc22fbcb25482c14c333a370154441b65bc.png)

---

## [Reply #70] colin wehrhan (@cwehrhan)
*Posted: 2024-04-09T04:49:42.828Z*

Is it possible to edit what is output standard on a logfile line? Right now its just:  
`2024-04-08 18:53:59> Microlab® STAR : Communication - progress; Connection to instrument is created.`

Ideally we’d like to slap the method name, computer name, etc on each line.  
`CoolTESTMETHOD computerID42 UserName 2024-04-08 18:53:59> Microlab® STAR : Communication - progress; Connection to instrument is created.`

Then push this data to a data lake for tracking purposes, then we could replicate what Tecan does right now with [Introspect](https://lifesciences.tecan.com/introspect) somewhat. It’s frustrating to do right now as each log’s name is a unique identifier, but the lines inside the files are not unique making the parsing of the upload challenging.

---

## [Reply #71] Gareth Price (@Gareth)
*Posted: 2024-04-11T09:06:17.042Z*

Why is it challenging? All that information is stored either in the file name or the top of the file, why does it need to be repeated in each line?

---

## [Reply #72] colin wehrhan (@cwehrhan)
*Posted: 2024-04-11T19:07:13.933Z*

If you run multiple Stars at the same time you can’t just open each file and dump the contents, you have append the file name to each row to make it unique etc. Or do a look forward in the file grab the STAR’s serial number then append it to each row. You can do this at multiple points after the file is created but it is extra data manipulation/pre-processing that I’d rather not have to do.

For example if I were to dump 4 Star’s log files that all ran at the same time with no manipulation you would not be able to tell which command went to which Star! You have to do some pre-processing to the log files making each command unique.

I would like to be able to just do a simple query of star name and errors, with no data manipulation to the log files. Maybe I’m just being picky haha

---

## [Reply #73] Gareth Price (@Gareth)
*Posted: 2024-04-12T09:07:44.231Z*

Sorry, I still don’t understand. The log file for each run will be unique, and in that file there is a robot identifier etc. Even if you have simultaneous runs, and you have configured the log files to be output into a network share or something, the log files themselves will be unique.

Are you doing this all on-line (as in as the file is being written) or something? What language are you doing this in?

---

## [Reply #74] Yolan Weiler (@weiyolan)
*Posted: 2024-07-08T12:37:26.007Z*

Hi Eric, thanks for the clear overviews. Do you know of a way to add a new personalised template to the Custom Dialog template selection list, among the other templates such as blank, Hamilton, 1 button, 2 buttons and 3 buttons ?

---

## [Reply #75] Yolan Weiler (@weiyolan)
*Posted: 2024-07-08T13:41:49.324Z*

Nevermind, I managed to find a solution using the information from this post:  
[Changing Color Options in Dialog Boxes - Hamilton (Venus) - Lab Automation Forums](https://labautomation.io/t/changing-color-options-in-dialog-boxes/2763/2)

I downloaded the Custom Dialog Template, via the [link](https://download.hamiltonsupport.com/wl/?id=hlQvIxADUrkOpe0Vq6lBpswTxzEVfWkf)   
and added the generated .cdt file to the Config folder: **C:\Program Files (x86)\HAMILTON\Config**. This even seems to work on Venus 6!

---

## [Reply #76] Yolan Weiler (@weiyolan)
*Posted: 2024-07-09T11:28:40.297Z*

**Error when importing dialog with multiple instances of the same image in venus 6.0.2**

Hi all,

I think I found a bug using the custom dialogs on Venus 6.0.2. When importing a dialog with several instances of the same image, two error messages pop up saying that the instance of the image already exists (see below).

I believe this is due to the way importing works, as it tries to embed a new image instance for every image it finds. So another unwanted side effect is that even the previously “*linked*” images will be embedded after import.

Images loaded using the pack://application url are not affected though (e.g. *pack://application:,/Hamilton.HxCustomDialogCore;component/Resources/Images*).

How will you take this up in your future Venus versions ?

![image](images/248_001_ba4338b7acc573ae2fe7c158caa326e60cfdcd9f.png)  
![image](images/248_002_5168f3c2b7c55276191243e26a7d96fdce789526.png)

---

## [Reply #77] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-07-09T15:35:21.110Z*

I was able to recreate the errors in 6.0.2, but then confirmed that it works without error in the forthcoming 6.2 which I will be posting about on the forum soon.

---

## [Reply #78] Yolan Weiler (@weiyolan)
*Posted: 2024-07-10T15:36:26.352Z*

Hey Eric, thanks for the quick confirmation!

As a bonus, here are two venus feature requests to add to the list ![:blush:](https://labautomation.io/images/emoji/twitter/blush.png?v=12 ":blush:")

1. The possibility to programmatically export/import all dialogs from a method/several methods. Unless there is a library out there that does this already?
2. Allow custom library functions to be displayed with an open- and closing block in the method editor, as I show in this [post](https://labautomation.io/t/custom-open-and-closing-block-function-in-venus-steps-editor/3900)

Thanks again and have a nice Wednesday,  
Yolan

---

## [Reply #79] Cole Ponsi (@cponsi)
*Posted: 2025-12-05T22:06:12.531Z*

This thread has not been active in a while, but I’d like to submit a feature/bug fix request. I have not yet used Venus 6, so I don’t know if this is already implemented. I’m just going off of my experience with Venus 4.

There is a graphical glitch in the Venus 4 method editor that displays incorrect sub-method names. After saving a .med file with “Save As…” and changing the file name, the sub-method calls are still displayed with the previous name. This persists after closing and reopening as well as saving again. See the example below where I saved “TestMethod1\_v1.med” as “TestMethod1\_v2.med”:

[![Screenshot 2025-12-05 151449](images/248_001_1da6bb18722bcb81e7171b2948968ccc14585592.png)

Screenshot 2025-12-05 151449343×205 31.1 KB](images/248_001_1da6bb18722bcb81e7171b2948968ccc14585592.png "Screenshot 2025-12-05 151449")

  

[![Screenshot 2025-12-05 151652](images/248_002_516b2a9820b6aa09a5279a335bc35056a484e11d.png)

Screenshot 2025-12-05 151652376×204 31.6 KB](images/248_002_516b2a9820b6aa09a5279a335bc35056a484e11d.png "Screenshot 2025-12-05 151652")

At first I thought this was causing the method to call sub-methods from previous versions of the script. Thankfully, I know this is just a graphical glitch because the HSL file uses the “\_\_filename\_\_” keyword when importing local sub-methods, and in testing, added functionality after saving is preserved.

If the local sub-method call displays cannot be changed with “Save As…”, then can we get an option to reload them? Maybe something like this:

[![Screenshot 2025-12-05 155213](images/248_003_2ad81f3bbebc13eaf1edde0357809f2e05d501a6.jpeg)

Screenshot 2025-12-05 155213291×166 17.7 KB](images/248_003_2ad81f3bbebc13eaf1edde0357809f2e05d501a6.jpeg "Screenshot 2025-12-05 155213")

Again, I don’t know if this has been resolved or not in Venus 6.

---

## [Reply #80] Florian Werner (@Florian)
*Posted: 2025-12-12T09:19:03.257Z*

Double clicking on the sub method call resolves this. I have several method where sub method calls feature historical names of the method when they were implemented.

---

## [Reply #81] bowlineknot (@bowlineknot)
*Posted: 2025-12-15T23:44:02.349Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) I’ve been developing a new method and it required me to compare a few liquid classes and labware definitions to nail down which one I wanted to use. It would of been nice to have a compare function for the selected liquid classes and labware definitions. There’s multiple tabs to flip over to check if something is different between the two choices.

---

## [Reply #82] Alvaro (@AlvaroCuevas_Hamilton)
*Posted: 2025-12-16T16:01:00.896Z*

[@bowlineknot](/u/bowlineknot) , there´s currently no parameters comparison tool but it´s a good suggestion. We´ll add it to our list and let you know as soon we have something ready to test.

---

## [Reply #83] zachary.milot (@zachary.milot)
*Posted: 2026-02-04T19:49:22.376Z*

![](images/248_001_78_2.png) Gareth:

> Programmatic exposure to settings: a lot of the settings for venus are performed in the config window, but it would be useful to allow configuration using an open format (JSON, YAML) to allow easier on-device configuration.

Also wanted to rekindle this and say that Github works perfectly for this use case. Just with a few notable caveats…

1. To make this work reliably you HAVE to create a repo for each method and ensure that dependencies such as labware, libraries, etc are also reliably saved in their proper directories. I suggest exporting to packages on a consistant basis if sharing from one machine to the other or ensuring libraries and labware are identical directories on both machines if you are developing across multiple systems.

   If you decide to sync the entire subdirectories this can lead to issues with .dll files being changed and moved and lead to significant reliability so only do one method directory = one git repository.
2. .hsl → .med is not reliable but your changes made will be tracked in HSL:

- If you adjust the hsl and then open the method editor it will fail (unless you only adjust the `Insert HSL` commands only. This is most likely due to activities binding (the comments with the hex stings after each command in the .hsl file made by the method editor.
- Your change in the method editor are tracked as HSL changes in the .hsl file (or .sub for submethod libraries which is in HSL)

---

## [Reply #84] zachary.milot (@zachary.milot)
*Posted: 2026-02-04T19:59:51.635Z*

### Feature Request: Multi-Tip Array Support, Bulk Parameter Editing, and DataFrame Integration

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) I would like to propose three significant enhancements to the VENUS environment to improve workflow flexibility, developer efficiency, and data transparency.

#### 1. Support for Array-Based Tip Type and Liquid Class Parameters

Currently, normalization tasks involving heterogeneous volumes often require complex looping or split sequences to handle different hardware configurations. I propose allowing pipetting commands to accept arrays for **Tip Type** and **Liquid Class**.

- **The Logic:** Since each XRP channel is independent, the hardware is already physically capable of picking up multiple tip sizes simultaneously. However, the software currently requires these to be managed in separate steps.
- **Proposed Enhancement:** Enable a single pipetting step to process an array of tip types.
- **Waste Handling:** To ensure safety, the software could default the waste tracking (e.g., Track Y Right) to the clearance required for the longest tip identified in the array. Smaller tips will eject safely within this larger clearance envelope regardless of the extra travel.

#### 2. Bulk Edit Functionality for Multi-Selected Steps

To streamline method development, I propose the ability to select multiple steps of the same type and edit their parameters simultaneously.

- **UI/UX Implementation:** Similar to “Bulk Edit” features in modern IDEs, users should be able to multi-select steps, right-click, and select “Bulk Edit.”
- **Wildcard Placeholders:** For parameters that differ across selected steps, the field should display a wildcard (e.g., `*`).
- **Synchronization:** Updating a specific field (e.g., changing the Liquid Class or Air Transport Volume) would apply that change across all selected steps while leaving unmodified “wildcard” fields untouched. This would drastically reduce human error when optimizing 20+ individual steps.

#### 3. Support for DataFrame Objects in Custom Dialogs (XAML)

To improve the runtime experience for operators, I propose the ability to pass **DataFrame-style objects** directly into the XAML editor for Custom Dialogs.

- **The Need:** Users often need to verify complex math in table formats or confirm that a CSV has been parsed correctly before the run begins.
- **Proposed Addition:** Enable a native “DataFrame” or “Table” object type within the XAML editor. Especially given the HSLExtension of the 2DArray this should be able to be displayed properly within custom dialogs which we love to use!

  This would allow developers to bind data to a DataGrid or similar control without having to manually concatenate strings into a single text block or build complex custom COM objects.

I would appreciate the Hamilton team’s feedback on whether these QoL improvements are on the roadmap for future VENUS versions or if there are existing HSLExtension workarounds for the array-based tip logic.

---

## [Reply #85] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2026-02-04T20:51:22.469Z*

Hi Zach,

If I understand you correctly, item 1 is already possible within VENUS. The 1mL Independent Channels can pick up different tip sizes and in the Aspirate step you can define an array of volumes and an array of liquid classes. Each liquid class would have to correspond to the proper tip type you picked up. This thread provides an overview of how this can be accomplished:

![](images/248_001_3261_2.png)
[Tip Handling for Widely Varying Volumes](https://labautomation.io/t/tip-handling-for-widely-varying-volumes/496) [Hamilton (Venus)](/c/hamilton-venus/7)

> Wondering if anyone has a good solution for this problem:
> I’m trying to create a universal, one-size-fits-all solution to cherry picking using incoming worklists for plate mapping and transfer volumes. The issue that keeps coming up is the huge range of transfer volume that we can expect (anywhere from 1 uL to ~800 uL, essentially the full range of a STAR channel pipette). The difficulty is programming the robot to pick up appropriately sized tips for each transfer; what I’ve done so far is:
> s…

FYI, XRP was the original working name for the VANTAGE, but it is not in use (though you may find vestiges of this nomenclature in service software, etc.).

I am not aware of plans to incorporate the other 2 suggestions, but I will relay them to product management!

Best regards,

Eric

---

## [Reply #86] pud (@pud)
*Posted: 2026-02-05T19:59:33.878Z*

I’d like a feature where the robot pauses execution whenever it hears loud cursing or “oh no stop stop stop” sounds in the vicinity

---
