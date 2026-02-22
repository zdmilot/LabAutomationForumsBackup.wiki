# Generating Mapping File on Append Mode

- **Topic URL:** https://labautomation.io/t/generating-mapping-file-on-append-mode/2230
- **Topic ID:** 2230
- **Total Posts:** 4

---

## [Question #1] Nat (@Nat)
*Posted: 2023-09-27T19:25:28.708Z*

Hi all,

**Is there a way to tell the program to automatically generate a new mapping file that is set to append after each run?**

For context, I am generating mapping files for protocols that involves cherry picking. The data handling step is within a loop since I am also using STAR channel optimization tool (for those who knows how the tool works). Since the data handling step is inside the loop, I have to set the mode to “append” in order to map all of the sequences after each loop.

The problem of using the append mode occurs when you doing multiple runs. For example, on the first run, it will automatically generate the mapping file with the file name given in the method (for example, “file\_name.csv”). Of course, it will generate the file only if the file\_name.csv was never created before. So, if you do not manually delete file\_name.csv before the second run, the new sequences will be added to the preexisting file name instead of putting it in a separate file.

Manually deleting file\_name.csv between each run is not a huge problem but heavily relies on human inputs. Therefore, if someone forgets to delete the previous file\_name.csv then it will be difficult and confusing to trace back to their sequences.

I also can’t use “” to generate the mapping file by number because the program will literally tell you that the placeholder is not compatible with append mode.

Apologies for the long explanation but is there a way to work around this issue by any chance?

Any help appreciated as always,

-Nat

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-09-27T20:09:56.964Z*

[@Nat](/u/nat) - If your mapping file code is already functional per your requirements, I would either change the name of the file used in each run to be unique and run-specific, or delete the file programmatically as part of the method prior to the code that generates the mapping report.

To delete the file prior to it being re-created, you can use a couple functions of the File library within the [HSLExtensions](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FHSLExtensions.Setup_v1.1.0.zip&mode=grid) suite of libraries. First, check to see if the file path of interest exists using the ‘Exists’ function:

[![image](images/2230_001_d052939ec7fc47952ab817cf5a71d8a9c6502add.png)

image836×276 11.1 KB](images/2230_001_d052939ec7fc47952ab817cf5a71d8a9c6502add.png "image")

This will return hslTrue (1) if the file exists, and hslFalse (0) if not. If it exists, then call the ‘Delete’ function to delete the file.

[![image](images/2230_002_1dc34c5a0efcf5a7095d01af30da2e7f827b86d4_2_517x165.png)

image838×268 10.9 KB](images/2230_002_1dc34c5a0efcf5a7095d01af30da2e7f827b86d4_2_517x165.png "image")

At this point, your code will work as intended without having to rely on somebody having to consistently delete a file manually.

The other option, which may be preferential as it would retain all generated run data without being deleted would be to use a unique file path name with each run, as opposed to a hardcoded value. There are many options here, but a common one would be to incorporate a date and time stamp as part of the file name. This can be done using the HSLTimLib library (installs with VENUS), which has functions that return the current date and time as formatted strings.

![image](images/2230_003_9ecfe9823b259cf03269dbadb90db405164d033e.png)

These date and time sub strings can then be incorporated into a string variable for the file path using one of the ‘StrConcatX’ functions of the HSLStrLib.

![image](images/2230_004_00d5b25931330401d00d92aef17e4bf96f7e2900.png)

You can even generate unique folders for each run using the ‘Directory’ library of HSLExtensions, which contains several functions for creation and management of folders and subfolders.  
![image](images/2230_005_8bdad566d04cbf175beacb264209f6d7f4f00e54.png)

Hope this helps.

-Nick

---

## [Reply #3] Nat (@Nat)
*Posted: 2023-09-27T21:09:33.814Z*

Hi [@NickHealy\_Hamilton](/u/nickhealy_hamilton)

Thank you for providing multiple solutions based on the need. Yes, my mapping file code works fine, the only issue was exporting it on different file names. I used the HSLTimLib Library to incorporate the date and time into file name and it works like a charm for each run!

-Nat

---

## [Reply #4] Christina (@Christina)
*Posted: 2025-05-13T15:28:34.822Z*

Hey Nick, just another note to say I used this tutorial and it saved me a bunch of time. Thanks to the Hamilton team for continually putting these examples up.

---
