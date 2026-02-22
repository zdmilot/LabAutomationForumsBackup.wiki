# Out of Memory error with Venus 4 + Venus Scheduler

- **Topic URL:** https://labautomation.io/t/out-of-memory-error-with-venus-4-venus-scheduler/5499
- **Topic ID:** 5499
- **Total Posts:** 3

---

## [Question #1] Travis (@tgraham)
*Posted: 2025-02-05T19:37:19.594Z*

I am having an issue with Venus Scheduler where running larger runs results in an Out of Memory error. The machine running it has 16GB of memory with plenty of ceiling, but the issue seems to be when the HxRun Application itself surpasses more than around 1100MB of memory usage as seen through task manager during the run. The memory usage seems directly related to how many plates my run has in it. If I do an 3 plate + 3 intermediate plates it runs fine and tops out on memory usage around 800MB. 4 Plates + 4 Intermediate plates crashes with an Out of Memory error as it exceeds the limit. I found I could get 4 Plates to run if I close all of the View Windows in Run Control (Scheduler, Trace, Deck Layout) and it just comes in under the limit. But 5 or more is out of the question. It’s not a PC issue I’ve encountered this on several PCs, in Simulation and Live runs. This is on Venus 4 on a Windows 10 machine.

Here’s what a 6 plate run looks like in scheduler. I watch Task Manager and every time a new thread kicks off the memory usage jumps by about 100MB.

[![image](images/5499_001_df8d06fa06739803ac98e11b4b21c04c0b17aebf_2_690x216.png)

image1488×466 38.9 KB](images/5499_001_df8d06fa06739803ac98e11b4b21c04c0b17aebf_2_690x216.png "image")

Task manager the moment it crashes out

[![image](images/5499_002_8933bd3024e65241a65f091fd448d2af0821c2aa.png)

image1115×163 8.28 KB](images/5499_002_8933bd3024e65241a65f091fd448d2af0821c2aa.png "image")

Error in the Trace

[![image](images/5499_003_759af412626a19d5d3e2e20dbdac8d518ccdc8cd.png)

image936×34 3.77 KB](images/5499_003_759af412626a19d5d3e2e20dbdac8d518ccdc8cd.png "image")

Any ideas or has anyone seen this behavior before?

Thanks!

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-02-06T14:20:38.986Z*

Yes, this behavior has been encountered before and there are some general and specific steps you can take to mitigate it.

**Overview**

During runtime execution of a VENUS Scheduler method, it is possible that an unspecified or out of memory error could occur, which results in an automatic abort. For a scheduled process, the memory usage increases as the amount of tasks are added and executed in the workflow. After a certain amount of tasks, the memory is exceeded and the error occurs. There are some general guidelines to avoid this problem and the use of a specific library that limits the inclusion of libraries that get added per task (which contributes to the increased memory usage).

To avoid this error, there are some general steps one can follow as well as specific libraries and a modified run control executable that can be implemented.

**General Steps**

1. Avoid using a parallel process in a scheduler method. Parallel processes use a considerable amount of memory. It is recommended to use pre & post activities instead. Please note that if you had parallel processes in a method, it is not enough to delete them from the method as the process can still exist in the method’s hsl file, just not being used. Confirm if still present by viewing the hsl file and deleting them from the code.
2. Avoid using Smart Steps in the scheduler methods. They ​use a lot of memory.
3. Do not include the smart steps library in any of the scheduled methods as it also takes up memory. If it is in your toolbox, it has not been removed.
4. Limit the inclusion of libraries as much as possible. Ensure that if a library is not being used by a method that it is removed.​

**Common Includes Library**

It is also recommended to utilize the [Common Includes hsl library](https://download.hamiltonsupport.com/wl/?id=eWnZrwBX0aChYcDNvP8GSU38ujKpKj3s) and add it to the scheduler workflow. When this hsl library is edited to specify your scheduler method libraries, it prevents the scheduler from unnecessarily loading the defined libraries again for each single process/task during runtime execution. See below for more details:

1. Add the Includes hsl library → Open the workflow in the HSL editor and add the line after copying the file to your libraries folder.
2. Open the “Common\_Includes\_2.hsl” in the HSL editor (see image below)
3. Remove any includes that don’t get used
4. IMPORTANT → Add ones you are using!

[![image](images/5499_001_8548829b2d37e38a6b05462e926c825e181525e9_2_690x193.jpeg)

image796×223 82.4 KB](images/5499_001_8548829b2d37e38a6b05462e926c825e181525e9_2_690x193.jpeg "image")

**LARGEADDRESSAWARE Run Control**

For older VENUS setups, use a modified run control executable to enable the /LARGEADDRESSAWARE option. This option will allow the program to use the available RAM for software versions before VENUS 5 (VENUS 5 and higher includes this option by default). See below for instructions:

1. At a minimum, Windows 7 64-bit is required​ and PC must be equipped with enough RAM >= 8GB
2. Make backups of the HxRun.exe and HxStandardLanguage.dll files found in the HAMILTON\Bin folder
3. Download the [zip file](https://download.hamiltonsupport.com/wl/?id=zCCQEx1aJx3rCYZRcnYs0Bzxjq1j8YMF) and replace the existing files in the Bin folder with the included HxRun.exe and HxStandardLanguage.dll files

I hope this helps!

Eric

---

## [Reply #3] Travis (@tgraham)
*Posted: 2025-02-06T18:30:15.306Z*

Thank you Eric!

I implemented the General recommendations and saw marginal improvements. Still crashed out.

Replacing the RunControl files worked like a charm though. It cruises around 1200MB on a 6 plate (12 active thread) run and completed without an issue.

Thanks again!

---
