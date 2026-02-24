# Simulation with Inheco ODTC on the layout

- **Topic URL:** https://labautomation.io/t/simulation-with-inheco-odtc-on-the-layout/3728
- **Topic ID:** 3728
- **Total Posts:** 3

---

## [Question #1] NFred (@NFred)
*Posted: 2024-05-27T08:03:56.758Z*

So as promised, I will start with my beginner questions ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

We have a protocol made for us by an outside specialist. I imported the method and the layout to a laptop where I’m running VENUS 6 for self-learning purposes. The first problem I run into is that the simulation throws an “error 1312” about the Inheco ODTC while trying to analyze the method at run time, and after that about all the steps that try to refer to the ODTC.

I gathered that using third party instruments like the ODTC have this problem in simulation, but is there a way to side-step this, and be able to run the protocol in simulation at all?

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-05-28T13:44:31.097Z*

Hi [@NFred](/u/nfred) ,

Most third-party drivers like this have a built-in simulation toggle that you feed in a variable.

[![image](images/3728_001_c3ba5977717e6a08667f35e66a4b8f6313eda74a.png)

image818×453 15.1 KB](images/3728_001_c3ba5977717e6a08667f35e66a4b8f6313eda74a.png "image")

1 = Simulation Mode so it will simulate connections and functions  
0 = Live Mode

You can either hard code it and switch as necessary for your testing, or you can make it a variable to feed in based on the actual state of Run Control.

The **HSLUtilLib** Library that installs with VENUS has a **GetSimulationMode** function that can be used to automatically switch the library into simulation mode if Run Control is also in simulation.

[![image](images/3728_002_47d483ff33c84f1a7069e8bcbd9e4d2884e34605.png)

image926×120 12.2 KB](images/3728_002_47d483ff33c84f1a7069e8bcbd9e4d2884e34605.png "image")

---

## [Reply #3] NFred (@NFred)
*Posted: 2024-05-29T07:50:08.555Z*

Thanks so much, I’ll dig into that ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---
