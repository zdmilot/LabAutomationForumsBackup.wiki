# Hamilton Python Script Not Writing to file

- **Topic URL:** https://labautomation.io/t/hamilton-python-script-not-writing-to-file/1304
- **Topic ID:** 1304
- **Total Posts:** 14

---

## [Question #1] tarun.chapman (@tarun.chapman)
*Posted: 2023-03-31T11:26:38.691Z*

Hi,

I’m posting this here rather than on the PyHamilton part of the forums due to the fact that I’m not actually using the PyHamilton software at the moment (due to work related IT issues). I have written a python script that reads a file, takes an input from that file, and then writes to another separate file. When I run the python script on its own it runs perfectly fine. Within the Hamilton Method Editor, I call the python script, which works fine, but when it runs the script, it seems to only be able to read files and not write to them. I’m assuming this is a permissions issue, but I’m having trouble finding out where to fix it; any help would be greatly appreciated.

Thanks  
Tarun

---

## [Reply #2] Dominik Buchner (@dominik.b)
*Posted: 2023-03-31T12:36:18.524Z*

Hi Tarun,

I’m doing something similar, so I don’t think it’s a permission issue. How do you figure that it actually reads the file? What exit code is returned to VENUS?

best  
Dominik

---

## [Reply #3] tarun.chapman (@tarun.chapman)
*Posted: 2023-03-31T12:43:57.905Z*

Hi Dominik,

I am not 100% certain that it is reading the file but I think its managing as it seems to read and split a string from a file, but then just doesn’t write to the csv that I want it to. The csv is meant to act as a check that a subsequent file-read is valid (essentially to check that the file I want it to read is of the right type). The aim is that it reads a file path, goes to check if the file a) exists and b) is of the right format, then writes to another file whether it is or isn’t valid, which is then read by Venus so that it gets the user to try put in a new input file rather than crashing with an error that “database or object is read only”, which I assume is because it’s trying to read it as though its a CSV when its being given a pdf/anything else.

Thanks  
Tarun

---

## [Reply #4] Stefan Golas (@Stefan)
*Posted: 2023-03-31T13:45:18.145Z*

Put a bunch of print statements (or logging outputs) in the python script so you can tell what line its getting to, and other data like current working directory. It could be hitting an error that isn’t getting sent back up to Venus.

---

## [Reply #5] tarun.chapman (@tarun.chapman)
*Posted: 2023-03-31T13:48:59.921Z*

Hi,

This might be a stupid question but where do I view print statements when I call it through venus? Obviously when I run the script on its own I can see it in the shell, but I don’t know where it would print to when being called from Venus.

Thanks!  
Tarun

---

## [Reply #6] Stefan Golas (@Stefan)
*Posted: 2023-03-31T14:00:13.994Z*

I dont know if there is any way. You may want to redirect the Python console output to a file

```
import sys
sys.stdout = open('/the/path/to/your/file', 'w')
```

At the end of the script call

```
sys.stdout.close()
```

[stackoverflow.com](https://stackoverflow.com/questions/47699023/how-to-write-console-output-on-text-file)

#### [How to write console output on text file](https://stackoverflow.com/questions/47699023/how-to-write-console-output-on-text-file)

**python-3.x, file, text, console**

asked by
[Dani DcTurner](https://stackoverflow.com/users/9068303/dani-dcturner)
on [04:02PM - 07 Dec 17 UTC](https://stackoverflow.com/questions/47699023/how-to-write-console-output-on-text-file)

---

## [Reply #7] Me (@luisvillaautomata)
*Posted: 2023-03-31T14:00:45.140Z*

For trouble shooting, you can also introduce message boxes into your Python scripts with tKinter. I find these to be useful for when testing various parts of the Python script.

---

## [Reply #8] Dominik Buchner (@dominik.b)
*Posted: 2023-03-31T14:47:33.756Z*

You can also put a sys.exit(“THIS IS YOUR STRING”) into different places in your script, this will get sent back to VENUS and prompted in the Tracefile.

€: This is also the only way I found to get data from python back into VENUS, because you can bind the return value to a variable and then use it in VENUS.

---

## [Reply #9] tarun.chapman (@tarun.chapman)
*Posted: 2023-04-04T13:34:02.581Z*

Thanks to you all! In the end I managed to do the part I was having difficulty with without using python. In case anyone has a similar issue: instead I used StrFind from HSLStrLib and looked for a substring of the file extension with the variable, in my case “.csv”. Not bulletproof but good enough to prevent accidents for what I’ll be doing at least.

---

## [Reply #10] Inna (@innamalwina)
*Posted: 2023-04-05T07:35:29.856Z*

I had troubles knowing why the application in FluentControl fails as the window closes immediately. So, I added logging (python library) to the .exe that it writes an extra log file, so you can manage to traceback the error history or information you are printing. (log.info(“…”) instead of print(“…”)). Then you at least know whats going on. Also, you can store the return value of each application. A return value of 0 means it succeeded, and 1 means it failed.

---

## [Reply #11] tarun.chapman (@tarun.chapman)
*Posted: 2023-04-25T11:20:06.612Z*

Thats very useful to know for future problems that will inevitably arise - thank you!

---

## [Reply #12] Matt Newsom (@mnewsom)
*Posted: 2023-04-25T16:13:14.180Z*

Another trick I’ve used for debugging scripts initiated through Venus is to sprinkle

`input("description")`

in as pseudo break-points. You’ll be able to read all of the print statements up to that point as well because the input step blocks Venus from closing the window. Can help narrow down where your program is failing. Just make sure that your window isn’t set to be minimized in the shell command through Venus and you should be able to see it.

---

## [Reply #13] tarun.chapman (@tarun.chapman)
*Posted: 2023-04-25T16:22:58.873Z*

A neat trick there - I’ll definitely be adding that to my repertoire ![:smiley:](https://labautomation.io/images/emoji/twitter/smiley.png?v=12 ":smiley:")

---

## [Reply #14] Karlis Blums (@kblums)
*Posted: 2023-11-10T15:12:14.041Z*

Hi,  
I had a similar problem, where the python script, when run through the command line, would successfully save the desired file, but did not manage to save the written file when executed through Venus. Specifying the full save path in the python script fixed the problem for me.

---
