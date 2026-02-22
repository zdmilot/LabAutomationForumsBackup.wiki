# Vector Database

- **Topic URL:** https://labautomation.io/t/vector-database/221
- **Topic ID:** 221
- **Total Posts:** 11

---

## [Question #1] Samuel Mohler (@smohler)
*Posted: 2022-09-02T01:01:55.606Z*

Okay enough is enough, can someone anywhere provide a step by step guide *screenshots encouraged* of a how to example of how to use this part of the platform.

This seems like the murkiest, black box, least utilized part of the platform, while at the same time something that has the power to answers a lot of business questions. (Logfile parsing, usage tracking, telemetry of operations)

So what the heck Hamilton… where them docs at, they’re not in any of the trainings🧐

---

## [Reply #2] Gareth Price (@Gareth)
*Posted: 2022-09-02T09:44:38.284Z*

I second this.

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-02T13:45:29.012Z*

I have shared what materials I have regarding the Vector Database [here](https://download.hamiltonsupport.com/wl/?id=bcZFtm51580iePPUWauvSHq8HSLX505y).

The database functionality was introduced way back in Vector 4.1. With Vector 4.2, Hamilton software was rebranded as VENUS one making it fun for all of us to keep track of our software revisions. Because we enjoy acronyms so much, VENUS stands for **V**ector **NE**w **US**er software.

I also included a brief ppt on Vector Database Plus - a separate installer that allows for more expanded functionality. Vector Database Plus is the Vector Database, which handles sample tracking and runtime actions as well as a way to insert and manage worklists. The difference is that in standard VENUS installs, every run produces its own database file accessible through the SQL Server. With Vector Database Plus, my understanding is that all information gets saved in a single database and you also get a full version of MSSQL Server. The benefit is that for IT purposes, data from all runs are saved in the same file so you can build custom run results to pull data from numerous runs or maybe go back to previous months and produce a result file from a run. All of this is done outside VENUS.

The other thing Vector Database Plus allows for is to store run information from numerous instruments in the same database. This is where the network sharing comes in. This functionality is not possible with the standard install and is moot anyway since you would end up with a network share with thousands of individual database files.

Stateside, the Vector Database Plus installer comes at an additional cost - I’m not sure how this is managed overseas. It would be best for you to work with your local representatives on such matters.

I am not aware of a more “customer-facing” guides, but I can follow up internally. The majority of our setups do not require a deeper dive into this functionality. This explains why it isn’t covered in our basic or even advanced training content. I also don’t explicitly train the applications support team on it either. As such, support will be limited.

All that being said, I hope you find what I posted to be helpful for your efforts.

---

## [Reply #4] Samuel Mohler (@smohler)
*Posted: 2022-09-02T16:40:58.186Z*

[![Screen Shot 2022-09-02 at 12.35.02 PM](images/221_001_3ab5d743ee1dd08d3ce9a7a495ff3db8ed66f52b_2_690x251.jpeg)

Screen Shot 2022-09-02 at 12.35.02 PM1920×700 102 KB](images/221_001_3ab5d743ee1dd08d3ce9a7a495ff3db8ed66f52b_2_690x251.jpeg "Screen Shot 2022-09-02 at 12.35.02 PM")

  
Alright [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) so it says the Database is on, then I opened up this Hamilton Vector Data Manager and see a DB is attached…but then ummmm

But what’s the next step to not just go to the `LogFiles\` to find out what’s happening on the STARs. There’s gotta be a ton of people also trying to google these get up and running questions as well but just give up quickly which is why I bet Hamilton doesn’t get a lot questions about this stuff ![:sob:](https://labautomation.io/images/emoji/twitter/sob.png?v=12 ":sob:")

---

## [Reply #5] Stefan Golas (@Stefan)
*Posted: 2022-09-02T16:46:55.584Z*

> VENUS stands for **V** ector **NE** w **US** er software.

Deep Hamilton lore.

---

## [Reply #6] Samuel Mohler (@smohler)
*Posted: 2022-09-02T16:48:17.022Z*

[@Stefan](/u/stefan) I feel like this forum is finally opening the dead sea scrolls of Hamilton lololol ![:rofl:](https://labautomation.io/images/emoji/twitter/rofl.png?v=12 ":rofl:")

---

## [Reply #7] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-02T18:30:57.496Z*

You’ll need to enable Sample Tracking in the system configuration so there is content. Once that is On and you run some methods, you will see more entries in the Database Manager.

---

## [Reply #8] Samuel Mohler (@smohler)
*Posted: 2022-09-02T19:12:59.920Z*

Okay so now I can get all the device to log their operations in a this database app and I can view it when I run the `Hamilton.HxVectorDbManager.exe` but this app seems to be just a viewer. Where is this structured data living? Are they one of the 3 file written to the log folder or are they somewhere else not that I have enabled this sample tracking?

---

## [Reply #9] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-02T19:56:12.806Z*

For standard VENUS installs, it purges everything into a separate database export in the LogFiles directory. The \*.mdf file is the real data ‘keeper’ and contains the data from the Vector database. The \*.ldf is a logfile of the Microsoft SQL Server.

I’m not sure if it will contain everything you are looking for though - my understanding is that it mostly pertains to the state of the labware during the run - the materials I shared provide a broad overview of the functionality and database design.

---

## [Reply #10] hoai nguyen (@chips-a-hoai)
*Posted: 2025-10-13T20:37:37.868Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)  
Where can i download Vector Database Plus? I am trying to connect to a remote server.

---

## [Reply #11] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-10-14T13:28:07.482Z*

Hi [@chips-a-hoai](/u/chips-a-hoai),

Vector Database Plus can be downloaded from this [link](https://download.hamiltonsupport.com/wl/?id=7ijWXrjp3j340nu8hT0UsdaFLMwARgoJ).

Thank you,  
Dan

---
