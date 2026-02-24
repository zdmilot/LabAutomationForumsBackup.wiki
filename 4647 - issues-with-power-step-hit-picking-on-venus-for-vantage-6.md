# Issues with Power Step (Hit Picking) on Venus for Vantage 6

- **Topic URL:** https://labautomation.io/t/issues-with-power-step-hit-picking-on-venus-for-vantage-6/4647
- **Topic ID:** 4647
- **Total Posts:** 5

---

## [Question #1] Caroline Fawcett (@cfawcett)
*Posted: 2024-10-06T12:02:48.313Z*

Hi there,

Our users are interested in doing some simple method dev using power steps. I was working through a hit picking power step on our Vantage, and it loads the file into the power step gui fine, but when we try to run in simulation mode, we get the following error:

2024-10-04 14:12:44.908 SYSTEM : Analyze method - progress; C:\Program Files (x86)\Hamilton\Methods\Metaphore\PCRCherryPicking\_V1.hsl(98) : error 1302: ‘ImportWorklist::ImportTxtWorklist2’ undeclared identifier  
2024-10-04 14:12:44.909 SYSTEM : Analyze method - error; An error occurred while running Vector. The error description is: Method contains syntax errors (0x23 - 0x2 - 0x35)

I also noticed that in the log file folder, there is a “PowerStepExceptionLog”, which indicates an application error:

Times UI Launched: 2  
Exception:  
Error in the application.  
Full Exception:

Error in the application.  
-2005530516 (D3DERR\_INVALIDCALL)

Happy to upload the whole file if needed.

Thanks so much for your help!

---

## [Reply #2] Caroline Fawcett (@cfawcett)
*Posted: 2024-10-06T12:11:28.267Z*

It seems to be specific to the Hit Picking Power Step (particularly the worklist import step), as the other power steps seem to run just fine.

---

## [Reply #3] Sorro (@Sorro)
*Posted: 2024-10-07T09:58:19.392Z*

Hi,  
I’m not familiar with the power steps, but it seems, as if there’s a variable called in this step that is not present in your worklist. Did you check this carefully?  
Best,  
Sorro

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-10-07T13:17:19.844Z*

Hi [@cfawcett](/u/cfawcett) ,

If you can please upload a pkg, I can take a look at the setup you are using to see if there is something missing. I will also need any worklist that you are using.

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-10-07T13:26:06.627Z*

I would also recommend uploading a trace file so we can confirm the exact software revision.

---
