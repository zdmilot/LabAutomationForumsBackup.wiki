# LVK Software Installation

- **Topic URL:** https://labautomation.io/t/lvk-software-installation/2341
- **Topic ID:** 2341
- **Total Posts:** 6

---

## [Question #1] Samuel Tomp (@STomp)
*Posted: 2023-10-24T15:54:52.605Z*

Hi there, we just got a new STAR installed and I’m working on getting it validated and running. We have an LVK that I want to use, but I’m having an issue getting the method to run. I’ve installed the software using the cd included with our LVK, but when I run the method I get the error: “SYSTEM : Execute method - error; An error occurred while running Vector. The error description is: C:\Program Files (x86)\HAMILTON\Library\LVK\HSLLVKService.hsl(82) : Class not registered (0x23 - 0x2 - 0x39)”

Has anyone ran into this before?

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-10-24T16:25:31.783Z*

Are you running from the LVK UI or directly running the method from Run Control? The LVK method can only be run from the UI.

If that’s not the case, then it sounds like there was an issue when installing so a reinstall or repair may be needed.

---

## [Reply #3] Samuel Tomp (@STomp)
*Posted: 2023-10-24T16:50:22.005Z*

I was trying both, when running through the LVK UI the method would abort after initialization with no error message which led me to try running in Run Control to see if I could find an error. That’s good to know it can only be ran from the UI though.

Unfortunately I tried reinstalling but it did not fix my issue.

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-10-24T16:58:13.124Z*

When running the LVK through the UI, a run trace will still be generated as if it were launched by any other method via run control. Could you please post a run trace after the run aborts when launching via the UI?

You can upload via the Hamilton [shared folder](https://download.hamiltonsupport.com/wl/?id=ztUaBHqQBnYresCYx5l1CG5rosE3ToFQ).

Thanks.

-Nick

---

## [Reply #5] Samuel Tomp (@STomp)
*Posted: 2023-10-24T18:53:43.665Z*

I uploaded the trace file, but I’m realizing this isn’t an LVK issue now and is instead an issue with our autoload. I think this is likely out of the scope of this forum now and will reach out to Hamilton support.

---

## [Reply #6] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-10-24T19:21:20.624Z*

Correct - this will likely be a simple fix for technical support.

Thanks.

-Nick

---
