# Issue "Error 1303 : Already defined"

- **Topic URL:** https://labautomation.io/t/issue-error-1303-already-defined/1977
- **Topic ID:** 1977
- **Total Posts:** 6

---

## [Question #1] Thib (@Thib)
*Posted: 2023-08-09T14:13:54.828Z*

Hi all,

I am working on Venus 5 with dynamic scheduler on a Vantage.  
Since today, I have an error when I lauch my workflow : error 1303 identifier ‘StringTable’ has already been defined’ C:\Program Files (x86)\HAMILTON\HSLMECCLibEnu.hs\_(79)  
I didn’t make any modification on my methods, I only had a hard reboot of Venus  
I tried restart everything.  
I have never created any variable named StringTable

I CopyPast all lines of my Init method to new one, I don’t have this issue anymore but now I have it on my main method on my workflow.

Thank you for your help  
Thibault

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-08-09T14:31:01.366Z*

It looks like you have had some extra copies of libraries brought in to your local install from previous pkg imports. Your error is being triggered because both copies of a particular library are being included by various dependent files of your workflow and methods, and during run analysis the compiler recognizes that and throws an error.

Fortunately the fix is simple. You have a copy of the following library file outside of of the default library folder.

[![image](images/1977_001_1c3ed18af57790f4cc1421bfd1364c13273ff8ea.png)

image854×262 17.3 KB](images/1977_001_1c3ed18af57790f4cc1421bfd1364c13273ff8ea.png "image")

In your case it appears that the extra copy is directly in the root of the Hamilton folder. Delete the copy and you should be set.

-Nick

---

## [Reply #3] Thib (@Thib)
*Posted: 2023-08-09T14:34:38.648Z*

It works !  
Thank you very much,

I didn’t installed any pkg recently, so I don’t know

Thank you Nick

Thibault

---

## [Reply #4] Bradley Bare (@BirdBare)
*Posted: 2023-08-11T22:31:08.947Z*

Can I hijack this thread and ask how you are liking the dynamic scheduler? I’m interested in your experience, how many methods are running simultaneously, and how many devices you are integrating.

Thanks!!

---

## [Reply #5] Thib (@Thib)
*Posted: 2024-12-02T16:39:59.607Z*

Hello,

I have this issue again on my Vantage Venus 5 with scheduler. Its is my 2nd task which does the error. (my 1st task is an init methode and my 2nd is my main method)  
I tried this fix, but it is not working, thus I have an error saying that this .hs\_ is missing.  
I tried to change my workflow, have multiple time the first task, and I still have the same error at the 2nd task.  
I tried to redo from scratch the .wfl and init.med (not the main .med) and I have still this error.

Do you have any idea ?  
Thank you  
Thibault

---

## [Reply #6] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-12-02T16:58:51.557Z*

Hi [@Thib](/u/thib) ,

Can you post a trace file of the error that you are encountering? An export would also be helpful to determine your issue. Based on your previous issues, I suspect a duplicate library is likely causing an issue where Task 1 is calling from one location and Task 2 is calling from another.

---
