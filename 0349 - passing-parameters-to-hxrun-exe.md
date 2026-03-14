# Passing parameters to HxRun.exe

- **Topic URL:** https://labautomation.io/t/passing-parameters-to-hxrun-exe/349
- **Topic ID:** 349
- **Total Posts:** 30

---

## [Question #1] Gareth Price (@Gareth)
*Posted: 2022-09-13T10:42:40.229Z*

I’d like to use HxRun to setup some automated testing of a method. Normally, we show a custom dialog for a user to select a file, which is then processed etc.

I understand that we can start run control from the command line via HxRun.exe, but is there a way to pass parameters/arguments to the method, so I can select the file automatically and not show the dialog? I don’t need help with handling the logic once I get the parameter, I just need help with the passing of parameters into the method.

Thanks in advance.

---

## [Reply #3] Samuel Mohler (@smohler)
*Posted: 2022-09-13T12:18:14.390Z*

I think you need to buy the scheduler software

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-13T14:06:50.042Z*

You can have a dedicated location for the parameter file and then the method just reads the file at the beginning to get the info. The method could delete or move the file after it is read in. It would require another process to download or overwrite the parameter file in the designated folder.

Otherwise, scheduler software can pass parameters to a method from a workflow, but you’d still need to select the parameter file from the workflow.

---

## [Reply #5] Samuel Mohler (@smohler)
*Posted: 2022-09-13T14:24:28.777Z*

~~Are there any plans in VENUS 5 to allow the passage of parameters or will this l always be an additional cost to purchase scheduling software.~~

~~This would be **suuuuuuuuuper** amazing for automated testing of method versions. If I can pass parameters to a method I can automate the passage of those parameters and for every new version check if some combination of inputs creates unforseen bugs.~~

---

## ~~[Reply #6] Eric Sindelar (@EricSindelar_Hamilton)~~
*Posted: 2022-09-13T14:54:18.910Z*

~~For VENUS five, installers for Scheduler and TADM are included.~~

~~But you don’t need scheduler to pass parameters from external files (csv, xls, json, etc.) or a database. You can do that within standard VENUS using the default file commands or libraries.~~

---

## ~~[Reply #7] Gareth Price (@Gareth)~~
*Posted: 2022-09-13T15:00:09.380Z*

~~Thanks Eric.~~

~~Unfortunately that won’t be what I need, though. The file I am asking the user to select is a worklist- this is custom for each run… I need to be able to send test worklists to the method to use instead of showing a dialog to allow the user to choose, if that makes any sense…~~

---

## ~~[Reply #8] Gareth Price (@Gareth)~~
*Posted: 2022-09-13T15:01:40.521Z*

~~![](images/349_001_1250_2.png) smohler:~~

~~> This would be **suuuuuuuuuper** amazing for automated testing of method versions. If I can pass parameters to a method I can automate the passage of those parameters and for every new version check if some combination of inputs creates unforseen bugs.~~

~~This here is exactly what I’m trying to do ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")~~

---

## ~~[Reply #9] Samuel Mohler (@smohler)~~
*Posted: 2022-09-13T15:14:31.601Z*

@gwp tried using the `FileDirectoryLibrary` to loop over a large set of example worklist but the library function `GetFilesInDirectory` didn’t work. I kept getting an invalid class string error even though I followed the docs on the input types.

---

## [Reply #10] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-13T15:19:22.795Z*

You’ll need to run the installer which I uploaded [here](https://download.hamiltonsupport.com/wl/?id=V1UIcLqX4nCtxbzxlY7n1qP1nLmzvhy0). But that is what I was alluding to - so long as you put the file in a designated location you can either give it the same name (overwriting as needed) or use commands such as the GetFilesInDirectory from the HSLFileDirectory library to get the file name, then you don’t need a user prompt in your method.

---

## [Reply #11] Gareth Price (@Gareth)
*Posted: 2022-09-13T15:24:32.940Z*

Unfortunately we can’t use logic like that, namely because we need unique worklists that are generated externally and are saved with unique names to a specific network location (and for regulated areas this folder has special perms), and we can’t iterate through all files in a directory because we need to keep all worklists in the same folder, even those already run. The way we have it is as we need it. Just I’d like to be able to send arguments into the method that can override that. I guess I could have “test mode” that looks at a special folder for testing, but as 1 run = 1 worklist, I’d need an external way to keep track of what worklists have been run for this test session. Calling it in a bash script for e.g. with an argument for which worklist to use would be much simpler and cleaner. I guess it’s just not an option without the scheduler software.

---

## [Reply #12] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-13T15:26:16.405Z*

Sorry, I should also point out that the Directory.hsl library in the HSL Extensions also has commands to GetFileNames, GetNewestFileName, etc. which you could also use instead of overwriting or moving files.

---

## ~~[Reply #13] Samuel Mohler (@smohler)~~
*Posted: 2022-09-13T15:48:27.592Z*

~~[![Screen Shot 2022-09-13 at 11.46.27 AM](images/349_001_fda8946e63ce7aab4f706c8e6573fe78a71a93a3_2_690x276.png)~~

~~Screen Shot 2022-09-13 at 11.46.27 AM1254×502 232 KB](images/349_001_fda8946e63ce7aab4f706c8e6573fe78a71a93a3_2_690x276.png "Screen Shot 2022-09-13 at 11.46.27 AM")~~

  
~~[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) found an error in the docs that holding me up me up. It needs to be **“\*.txt”**\* instead of **“.txt”** for the filter command.~~

---

## ~~[Reply #14] DanHartman_Hamilton (@DanHartman_Hamilton)~~
*Posted: 2022-09-13T15:55:26.940Z*

~~While it isn’t possible to directly pass a parameter to a method by way of the Executor class, the parameter file Eric mentioned at the start achieves the same thing. The file could be as simple as a text file sitting in a designated location (i.e. “HAMILTON\Parameter Files”) that only has one line of information, that being the file path of the worklist for the run. When the method starts, it opens this file and reads in the one line to be stored in your worklist variable, then everything proceeds as normal.~~

~~The added functionality you need is something to change the name of the worklist in the parameter file. This could be as simple as a user opening and changing the worklist file path manually, or using a different software tool to change it automatically. Your automated setup would need a way to change the file path either way, however in this case it needs to handle writing to a file instead of passing the information as a method parameter.~~

~~We use this technique when working with third-party integration software to send/receive information between the integration software and VENUS during runtime.~~

---

## ~~[Reply #15] William Cunningham (@WilliamCham_Hamilton)~~
*Posted: 2022-09-13T16:28:19.985Z*

~~Hi all,~~

Just to add to Dan’s response, yes, it would likely require some kind of a “Developer Mode” switch within your Method or at the very least a “GetSimulationMode” condition, to determine whether to use the user input or the “parameter file.” As for editing the value of the file, at least in a Windows environment it’s pretty straightforward writing a line to a text file, and the Method can delete the file if needed after reading it.

Just to clarify on Scheduler, a Scheduled Method can accept parameters, but only from a Workflow, which is an alternate “Method” file type that uses specific steps to call out and execute Methods in the scheduled environment. Having Scheduler would not allow you to call a Method directly from a command line or script with specific parameters and would still result in the same situation as previously encountered: At some point, that input needs to be retrieved somehow (user dialog, flat file, database, etc.).

As a side note, I would also recommend using HSLExtensions over any specific File/Directory libraries we had previously as long as the function needed exists in it, as HSLExtensions doesn’t require a DLL to be registered to function, while most of the others do.

~William

---

## [Reply #16] Stefan Golas (@Stefan)
*Posted: 2022-09-13T17:01:40.781Z*

Im happy to show how to do this (or any other unique method request) in PyHamilton, passing parameters to a method can be accomplished fairly easily in a lot of forms. [@Gareth](/u/gareth) if you want to send a message with some brief details of your method I can post an example that very simply elucidates how to implement this.

---

## [Reply #17] Martin (@Martin)
*Posted: 2022-09-13T17:38:25.176Z*

~~For me it sounds like [@Gareth](/u/gareth) just needs the parameters for the command line to start a method with HxRun.exe immediately (without loading the file within HxRun and hit the start button).  ~~
~~This can already be done in Venus 4.5, e.g. with a desktop shortcut or command line using~~

~~“C:\Program Files (x86)\Hamilton\Bin\Hxrun.exe” " -~~

~~parameters can be  ~~
~~-t meaning that HxRun terminates after the run  ~~
~~there are more, but I dont have them in mind. Will look it up tomorrow. One is to run HxRun minimized, maybe you need a parameter to immediately start. Will let you know tomorrow.~~

~~Since you talked about testing: There is a Unit Test tool to test Hamilton submethods. It is called Vector Unittest Framework. Maybe it is just what you are currently setting up.~~

---

## ~~[Reply #18] bowlineknot (@bowlineknot)~~
*Posted: 2022-09-13T18:41:36.212Z*

Oh, that’s super interesting that there’s a unit test tool. Do you have more information on the Vector Unit test Framework?

---

## [Reply #19] Samuel Mohler (@smohler)
*Posted: 2022-09-13T18:43:44.388Z*

Good lord this would be the dream right. But you cannot pass a parameter to a method from the cli. Man if you could though and if they updated the cli to allow parameter passing you could set up a git commit process so when people commit changes you could auto run and catch any stdout errors.

I guess this would mean though you’d need to beable to install VENUS in some sort of docker container thought and run in a headless mode. ![:thinking:](https://labautomation.io/images/emoji/twitter/thinking.png?v=12 ":thinking:")

~~Just spit balling now~~

---

## ~~[Reply #20] Gareth Price (@Gareth)~~
*Posted: 2022-09-14T09:12:17.938Z*

I know about the /t /r arguments, this is more about passing custom arguments to the method rather than those few to the run control.

I too am interested in the unit test tool. Would you be able to upload it/have more info?

---

## [Reply #21] Gareth Price (@Gareth)
*Posted: 2022-09-14T09:13:13.936Z*

I was expecting you to suggest pyhamilton. However for lots of reasons we can’t use it (at least for the current projects). Stuff like this is easy in python in general, but we need to stick to venus.

---

## [Reply #22] Martin (@Martin)
*Posted: 2022-09-14T14:43:49.073Z*

Well, as far as I know, custom arguments cannot be used as input for methods, only for submethods. Thats what the Vector Unittest Framework covers.

Unfortunately, I do not have the installer which is needed. Maybe [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) or [@WilliamCham\_Hamilton](/u/williamcham_hamilton) can help out?

---

## [Reply #23] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-14T15:14:05.869Z*

I do not have a library or method called Vector Unit Test Framework. I will reach out to my colleagues to try and find out more.

---

## [Reply #24] Pete Werner (@Pete)
*Posted: 2022-09-14T21:04:23.878Z*

What is the relationship between Venus and Venus Scheduler? Is the Scheduler a separate application, a component of venus, etc.?

---

## [Reply #25] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-14T21:19:48.916Z*

VENUS Scheduler, like TADM, is a component of VENUS. My understanding is that the installers actually just unlock those functions within VENUS. So, they aren’t separate applications. With VENUS five, these installers are included along with the base software.

---

## [Reply #26] Yolan Weiler (@weiyolan)
*Posted: 2025-09-01T09:03:15.853Z*

Is there a way to launch HxRun in simulation mode using flags like -r and -t ? The docs don’t mention this so I doubt it is currently supported.

“C:\Program Files (x86)\HAMILTON\Bin\HxRun.exe” “C:\Program Files (x86)\Hamilton\Methods\SomeMethod.hsl” -r -t **-SimulationFlag**

---

## ~~[Reply #27] Matthew Smith (@MatthewSmith_Hamilton)~~
*Posted: 2025-09-02T17:48:27.584Z*

~~Hi [@weiyolan](/u/weiyolan), launching HxRun in simulation or not in simulation based on an external call is not very easy to do prior to Venus 6. I do not know of any simulation flags like those you mentioned, but I do know we did with the method manager 2 that was released a few years ago. I would have to dig through it to figure out how exactly it controlled the simulation toggle.~~

~~As far as the command line options go, this is all that I am aware of:  ~~
~~[[drive:]path]filename: Specifies the method file to open. Go to Method File Types for valid file extensions. If no path or a relative path is specified, the base path is the default methods path.  ~~
~~-r: Run method immediately.  ~~
~~-t: Run method immediately and terminate when method is complete.  ~~
~~-c: Execute HxRun from an editor.  ~~
~~-minimized: The window is minimized to the taskbar.~~

~~That being said, if you are using Venus 6 and have access to the Swagger ui then this can be done very easily. If you call your method to be started through Swagger then simulation is one of the input parameters for the load command:  ~~

~~[![image](images/349_001_2c3097169086efcdeb2b8dec8e2967a61329b330.png)~~

~~image743×453 11.3 KB](images/349_001_2c3097169086efcdeb2b8dec8e2967a61329b330.png "image")~~

---

## ~~[Reply #28] max (@max)~~
*Posted: 2025-09-04T05:25:32.764Z*

~~would be interested to get to know how to toggle simulation mode prior to Venus 6 - so happy if you could look it up [@MatthewSmith\_Hamilton](/u/matthewsmith_hamilton)~~

---

## [Reply #29] Matthew Smith (@MatthewSmith_Hamilton)
*Posted: 2025-09-04T16:18:32.742Z*

Hi Max,

Eric shared a link here [Library Downloads (Links)](https://labautomation.io/t/library-downloads-links/1052) that has a shared folder for various libraries and tools. In there you will find the Method Manager 2 which was released in 2021. That is a standalone gui with a .dll called MethodManagerHelper.dll that has a function called “SetSimulation”. The gui utilized this function in conjunction with a toggle switch for setting the global simulation of the device it finds in your system configuration editor. I am sure this function can be used for inputs other than a toggle switch.

Matt

---

## [Reply #30] max (@max)
*Posted: 2025-09-04T16:51:07.963Z*

thanks a lot [@MatthewSmith\_Hamilton](/u/matthewsmith_hamilton)

---

## [Reply #31] Yass (@Yass)
*Posted: 2025-09-05T07:43:19.895Z*

Hi Max,  
You can use the function with “on” or “off” as inputs.

Regards,

---
