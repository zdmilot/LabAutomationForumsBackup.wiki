# Questions about Venus 6.3+?

- **Topic URL:** https://labautomation.io/t/questions-about-venus-6-3/5965
- **Topic ID:** 5965
- **Total Posts:** 10

---

## [Question #1] Brandon (@Brandon)
*Posted: 2025-04-30T19:17:32.571Z*

Hi [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) and [@AlvaroCuevas\_Hamilton](/u/alvarocuevas_hamilton),

I saw the Web API manual you posted and all the nice features that Venus 6.3 adds and was wondering how I might be able to get a copy to test deployment for my team.

I’ve taken both basic and advanced software training and the service engineering training(in feb) and was able to get a copy of 6.2.2, but 6.3 looks to address a lot of our problems.

Would you be able to provide details for how to proceed?

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-04-30T19:19:06.836Z*

VENUS 6.3 is not released yet, but when it is, we will make a post on the forum with the info and updated materials.

---

## [Reply #3] Brandon (@Brandon)
*Posted: 2025-04-30T19:31:16.980Z*

Is there an anticipated release date for it or possibility for early testing?

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-04-30T20:11:22.917Z*

I don’t have a specific date other than it should be soon as in within a month. We do not provide early release candidates for testing.

---

## [Reply #5] Alex (@agibbs)
*Posted: 2025-04-30T20:48:39.587Z*

Hi [@Brandon](/u/brandon) [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) I’m new; just starting to work with the Web API (Venus 6.2). Seeing mention of a Web API manual is a welcome sight (been going from only swagger thus far, struggling with error-detection). Would you be willing to repost a link to the Web API Manual?  
Thanks!

---

## [Reply #6] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-04-30T21:06:08.451Z*

See this post:

![](images/5965_001_48.png)
[Hamilton Venus 6 COM Interface - Different from Venus 4](https://labautomation.io/t/hamilton-venus-6-com-interface-different-from-venus-4/5834/14) [Hamilton (Venus)](/c/hamilton-venus/7)

> In this link you can download:
> Code samples in .NET, React and Angular
> REST API Programmer´s manual (6.3 draft)
> A simple test HTML to demo the basic functions to load/start/unload a method and get the run state.
> A powershell to enable SwaggerUI. It must be run from an elevated PowerShell (Start > PowerShell > Run as Admin). The script will update the needed json file, restart the VENUS services and open SwaggerUi in the browser.
> Alternatively can follow the instructions in the text file to …

---

## [Reply #7] hoai nguyen (@chips-a-hoai)
*Posted: 2025-10-14T17:02:02.702Z*

Woah! My mind is blown with 6.3! Is it no longer relying on Microsoft Sql server?! I was trying very hard to get previous version to work on a silicone Macbook, with much failure due to the SQL database that was required. It looks like 6.3 has moved away from Microsoft SQL Servers and to a Docker container for the server? If so, what kind of server is it using now?

---

## [Reply #8] Alvaro (@AlvaroCuevas_Hamilton)
*Posted: 2025-10-14T19:31:49.980Z*

VENUS 6.3 still uses SQL server to store the run and sample tracking data.

Please keep in mind that VENUS has only been validated on Windows. Mac and Linux are currently not supported.

Best regards,  
Alvaro

---

## [Reply #9] hoai nguyen (@chips-a-hoai)
*Posted: 2025-10-14T19:55:26.379Z*

![](images/5965_001_48.png) AlvaroCuevas\_Hamilton:

> SQL server to store the run and sample tracking data.

Any plans to move away from using Microsoft SQL server for run/sample tracking data? maybe use something more universal like a Postgresql?

---

## [Reply #10] Alvaro (@AlvaroCuevas_Hamilton)
*Posted: 2025-10-15T14:45:34.237Z*

There are no plans to move away from SQL at this moment, nor to support other OS besides Windows.

---
