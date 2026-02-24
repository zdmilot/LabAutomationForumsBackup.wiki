# Parallel programming in VENUS

- **Topic URL:** https://labautomation.io/t/parallel-programming-in-venus/3566
- **Topic ID:** 3566
- **Total Posts:** 11

---

## [Question #1] Dominik Buchner (@dominik.b)
*Posted: 2024-05-03T07:47:07.081Z*

Hi there,  
another thread here got me curious:  
What are my options for parallel programming in VENUS. I no the parallel forking in VENUS but it only works in the main method and not in sub methods. I read about the fork and join library but don’t have any insight into this.  
I also don’t think this was covered in the advanced VENUS programming course I attended. Could somebody please enlighten me and send me on the right track to do my research? E.g. I’d like to do stuff while the MPE² is processing samples.

best  
Dominik

---

## [Reply #2] Gareth Price (@Gareth)
*Posted: 2024-05-03T08:24:35.906Z*

Have you had a look at the Help menu in Venus?

Generally I’d use hsl blocks and `Fork`/`Joins`. This is a relatively common idiom in lower level programming languages: [CS 365: Lecture 13: Fork/Join Parallelism](https://ycpcs.github.io/cs365-spring2017/lectures/lecture13.html#:~:text=Fork%2Fjoin%20parallelism%20is%20a,solutions%20can%20then%20be%20combined).

[![image](images/3566_001_25daf43ed854ef1776b39a98bee80771cf330cae.png)

image1216×1032 43.3 KB](images/3566_001_25daf43ed854ef1776b39a98bee80771cf330cae.png "image")

The main catch is that you cant use step variables, as you just give the step name to the `Fork` function. As the help says, you have to pass in any variables it does need through global variables.

FWIW, parallelising the MPE2 is possible and can be very useful.

---

## [Reply #3] Dominik Buchner (@dominik.b)
*Posted: 2024-05-03T08:38:35.387Z*

As I do not come from a C background: Could you show this in an easy example in the method editor itself? From that snippet I don’t really get the logic.

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-05-03T20:32:00.560Z*

Hi Dominik,

We have a library which can be used in method editor which allows for use of fork and join for flow control while providing a layer of abstraction above using in-line HSL or programming in HSL method editor.

[Fork and join lib](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FForkandJoin%20Library.zip&mode=grid)

To use the **fork function**, you provide a string variable input (or can hardcode the string) of the name of a local submethod or the name of a library function included with the method. This will asynchronously begin execution of the selected submethod or function in a parallel thread, while immediately continuing execution of subsequent method or function steps in the other thread. The fork function returns a numeric ‘thread handle’ variable, which can be used subsequently used downstream with the join flow control directive.

[![image](images/3566_001_72df2bf187a9d152e8be3b9cdf7fe78ac620aacd_2_517x249.png)

image935×452 85.7 KB](images/3566_001_72df2bf187a9d152e8be3b9cdf7fe78ac620aacd_2_517x249.png "image")

As [@Gareth](/u/gareth) mentioned, the fork call does not support submethods or functions that use parameters. However, the submethod/function called by the fork can wrap around other functions that use parameters. For external configuration of local variables within the forked function, either approach will require the use of either task-local or global variables.

The **join function** is optional, but can be extremely useful for flow control depending on what the forked function/thread is doing. Once forking a thread, you can either let the forked thread run in parallel until it completes while the method trucks along, or you can use the join later on in the method as a a bookmark to halt method execution at a desired point until the forked thread has completed or returned. To use the join call, simply provide the numeric thread handle variable returned by the fork.

[![image](images/3566_002_4e73a796591852dfc484bdac45676b12fce7d261_2_517x247.png)

image929×445 80.2 KB](images/3566_002_4e73a796591852dfc484bdac45676b12fce7d261_2_517x247.png "image")

Another option to communicate or signal between parallel threads is through the use of events. This is their typical use in VENUS.

See below for a basic example of using fork and join for flow control and parallel execution in method editor:

![image](images/3566_003_b3c8e31ab10bb6ac6a2db03f80e3ad0a767b582e.png)

Thanks.

-Nick

---

## [Reply #5] Cole Ponsi (@cponsi)
*Posted: 2024-05-06T19:25:29.283Z*

Hi Dominik,

I love the contributions by [@Gareth](/u/gareth) and [@NickHealy\_Hamilton](/u/nickhealy_hamilton) in this thread, but I wanted to highlight another strategy that effectively allowed me to parallel process within submethods. For this, I utilized global event objects.

You can initialize events with global scope by navigating to Method>Global Variables:

![ParallelProcessing1](images/3566_001_8c6118a3bfccd57f4a06a342dc5e6a4012edad0b.png) ![ParallelProcessing2](images/3566_002_fdcfea7aebe8bf1c196117a8ed3ece886c584f12.png)

Begin your parallel process before your submethod call in main(). Insert a “Wait for Event” step at the start of your process and reference your event handle.

[![ParallelProcessing3](images/3566_003_f8fb698b1db2e95c4ab7e56b7fcc0a77b273a4a2_2_552x189.png)

ParallelProcessing31058×364 31.7 KB](images/3566_003_f8fb698b1db2e95c4ab7e56b7fcc0a77b273a4a2_2_552x189.png "ParallelProcessing3")

In your submethod, include a “Set Event” step referencing the event handle. This effectively delays the fork until a particular step in your submethod is reached.

![ParallelProcessing4](images/3566_004_1bdb04aeba137adc9bff4cbe3b41b8c3c16827b0.png)

I like this approach because it gives me flexibility to trigger a parallel process basically whenever I want to. You can even configure your process accordingly using multiple event handles and conditional statements. It’s also friendly with loops, as when the “Wait for Event” command is run, the event object’s state is reverted so that it may be triggered again. Let me know if you find this helpful!

---

## [Reply #6] Dominik Buchner (@dominik.b)
*Posted: 2024-05-06T19:41:07.503Z*

Hi all,  
just wanted to say: Thanks for the help, great new ideas to wrap my head around in the next few weeks ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #7] cbcbcbc (@cbcbcbc)
*Posted: 2024-05-10T19:52:24.710Z*

This is amazing - I had been thinking about this question myself just this week. Thanks everyone!

---

## [Reply #8] bryank (@bryank)
*Posted: 2025-03-19T18:00:40.851Z*

Thank you the fork/join library works great for what we are doing

---

## [Reply #9] Matt Spaziani (@spazianim)
*Posted: 2025-04-16T19:04:57.290Z*

Great info on here. One question I have - does anyone know how to get an infinite timeout for the Join command? I have a process that I don’t want to have continue until a user clicks a dialog box in the forked submethod, and while I can just set it to a high number, I wanted to see if it was possible to have it be infinite.

---

## [Reply #10] Oliver Sanderson (@OliverSanderson)
*Posted: 2025-04-16T19:23:35.355Z*

Haven’t tested it but I assume a value of `hslInfinite` would do the trick:  

[![hslInfinite](images/3566_001_b96af901cf677fbf045cb0caea4a392f1e9273a1.png)

hslInfinite1070×200 5.48 KB](images/3566_001_b96af901cf677fbf045cb0caea4a392f1e9273a1.png "hslInfinite")

---

## [Reply #11] Matt Spaziani (@spazianim)
*Posted: 2025-04-16T19:40:46.924Z*

100% forgot that hslInfinite was a thing. It seems to work - just tested it for a full minute and had no issues. Thank you!

---
