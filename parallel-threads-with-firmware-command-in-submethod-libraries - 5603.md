# Parallel threads with firmware command in submethod libraries

- **Topic URL:** https://labautomation.io/t/parallel-threads-with-firmware-command-in-submethod-libraries/5603
- **Topic ID:** 5603
- **Total Posts:** 14

---

## [Question #1] Martin (@Martin)
*Posted: 2025-02-24T12:31:39.059Z*

Hey Hamilton experts,

i am wondering if there is a solution for starting a parallel process in a submethod library containing a firmware command (or actually any step requiring the instrument property.

In more detail, I have a main method “A.med” including a submethod library “B.smt” and within “B.smt” I want to start a parallel process in function “C” by using the HSL command

\_intAsyncDHandle = Fork(“\_PerformDAsync”);

The problem is, since I want to use a firmware command in \_PerformDAsync, I need the instrument passed to this function.

Within function “C”, I have the instrument as an input parameter, but its scope is local. The private function \_PerformDAsync requires the instrument, but how can I pass it from “C” to “\_PerformDAsync” ?  
The HSL help file only gives the hint “Any data has to be passed into a function that a new thread is to execute by global variables.” (topic: Parallelism Code Examples)

Thanks in advance  
Martin

---

## [Reply #2] hoai nguyen (@chips-a-hoai)
*Posted: 2025-02-24T15:39:56.901Z*

![](images/5603_001_48.png) Martin:

> In more detail, I have a main method “A.med” including a submethod library “B.smt” and within “B.smt” I want to start a parallel process in function “C” by using the HSL command

I am pretty sure you can do this. You just need to pass in the Instrument argument.  

[![Screenshot 2025-02-24 at 7.39.10 AM](images/5603_002_b1be56ca6d89acf66dc1f2124b19c4009a220bec_2_690x337.png)

Screenshot 2025-02-24 at 7.39.10 AM1413×692 40.3 KB](images/5603_002_b1be56ca6d89acf66dc1f2124b19c4009a220bec_2_690x337.png "Screenshot 2025-02-24 at 7.39.10 AM")

---

## [Reply #3] Martin (@Martin)
*Posted: 2025-02-24T16:58:19.970Z*

thanks for replying but that’s not my issue.  
Yes, I can pass the instrument to the submethod (B), but within B I want to start the private submethod C as a parallel process using the HSL command Fork() and here I cannot pass the instrument as an input parameter.

---

## [Reply #4] hoai nguyen (@chips-a-hoai)
*Posted: 2025-02-24T18:40:00.975Z*

Here’s what could be done (untested code):  
A.med contains a global variable of your parallel process, e.g \_fork  
Import your C.smt with device.

Create a D function, and call on C submethod in that function

In B, execute your code with fork command calling D.

[![Screenshot 2025-02-24 at 10.38.32 AM](images/5603_001_3990719b637356f4973b80c221b092a592c51620_2_690x204.png)

Screenshot 2025-02-24 at 10.38.32 AM1006×298 30 KB](images/5603_001_3990719b637356f4973b80c221b092a592c51620_2_690x204.png "Screenshot 2025-02-24 at 10.38.32 AM")

  

[![Screenshot 2025-02-24 at 10.39.23 AM](images/5603_002_2aefd2648a3c4573913f1762578e55aa1a5dc2f8_2_690x108.png)

Screenshot 2025-02-24 at 10.39.23 AM1002×157 11.5 KB](images/5603_002_2aefd2648a3c4573913f1762578e55aa1a5dc2f8_2_690x108.png "Screenshot 2025-02-24 at 10.39.23 AM")

---

## [Reply #5] Will Turman (@WillTurman)
*Posted: 2025-02-24T19:17:32.871Z*

![](images/5603_001_48.png) Martin:

> here I cannot pass the instrument as an input parameter.

This makes sense if you think about an instrument as a single thread executing serialized instructions. Parallel processes are effectively for non-instrument asynchronous processes (i.e. execute command on an integrated device whose driver doesn’t have a status function).

I’m trying to imagine a scenario where you’d want to fork an instrument process to achieve parallel execution on a single instrument, and am coming up with very few use cases - perhaps something like using the channels/iSwap when a 96 MPH is performing an in tip chromatography based purification?

Even if it were possible, thinking about the failure modes and recovery options for simultaneous execution of pipetting or instrument commands makes my head hurt.

---

## [Reply #6] Martin (@Martin)
*Posted: 2025-02-25T14:58:42.468Z*

Thanks [@chips-a-hoai](/u/chips-a-hoai), this might work (did not test) but the background of why I wanted to have the parallel function in a submethod library is the three-layer-architecture recommended by Hamilton. Therefore, I actually don’t want function D to be located in the main method, but since it must definitively run as parallle process, I have no other choice, as it seems.

[@WillTurman](/u/willturman) there are many use cases where you would like to have parallel processes running. Indeed not, when these processes control the same sub-device (pipetting channels and 96 MPH are tightly connected), but if you think about a heater shaker or centrifuge running while you want to preper the following dilution step or - as in my case - checking a sensor installed at our air exhaustion unit (only for safety reasons).

---

## [Reply #7] Julian (@Julian)
*Posted: 2025-02-26T10:01:14.246Z*

You could do as follows:  

[![image](images/5603_001_049e091d3fff6a4ee461f61ba3612d70b30b7a4b_2_690x141.png)

image1394×285 140 KB](images/5603_001_049e091d3fff6a4ee461f61ba3612d70b30b7a4b_2_690x141.png "image")

  
Left side would be the function in your smt where you could pass parameters to (hard coded here). You then put them on task locals (also the ones you need to grab the device reference in the parallel process). The you fork your actual parallel process which is shown on the right (whithin the same smt).  
As has been mentioned, logic may have to be added to prevent parrallel access to the same device if it’s physically impossible.

---

## [Reply #8] Martin (@Martin)
*Posted: 2025-02-26T12:14:38.492Z*

Thanks [@Julian](/u/julian) for your help, I think this is the right way to go.

One issue still exists though. When I remove the instrument from the input parameter list, the ML\_STAR functions (including sending a firmware command) is not available anymore and I get the syntax error for the respective line (see image)  

[![image](images/5603_001_ee32eaeea085d5ab368a6bd4c486883bd3cc6fba.png)

image1048×482 5.82 KB](images/5603_001_ee32eaeea085d5ab368a6bd4c486883bd3cc6fba.png "image")

I could solve the syntax error by initializing the ML\_STAR object within the same HSL code part as the firmware command:  

[![image](images/5603_002_44e13350bf74af89f2cc7f320b7aabb33894b852.png)

image1046×157 3.65 KB](images/5603_002_44e13350bf74af89f2cc7f320b7aabb33894b852.png "image")

But still I get an error during runtime for this line saying “bad argument (0x23 - 0x1 - 0x34)” I guess I am missing the link between setting a firmware command via method editor using Command and Parameter  
![image](images/5603_003_9595fbf0c2677e87700743fa87565e3642176b65.png)  
and the way to do it in HSL code. Do you have an idea?

---

## [Reply #9] Julian (@Julian)
*Posted: 2025-02-26T13:10:17.649Z*

I see, in case you want to still use functions from the toolbox instead of pure hsl, I would do as in my example and just call your actuall function with the device as input parameter from the function that’s started in parallel. In my example that would be “\_FunctionWithParameter(ML\_STAR,…)”. In “\_FunctionWithParameter” you’d then see all ML\_STAR steps as usual.

So in your initial example:  
\_intAsyncDHandle = Fork(“\_Helper\_PerformDAsync”);  
and in \_Helper\_PerformDAsync you would then fetch the device ref and call \_PerformDAsync with the device as input.

I hope that’s somewhat clear ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #10] Martin (@Martin)
*Posted: 2025-02-26T14:46:54.153Z*

I hope I understood it correctly, but if I define \_Helper\_PerformDAsync with input parameters (e.g. ML\_STAR) and then call the function using  
\_intAsyncDHandle = Fork(“\_Helper\_PerformDAsync”);  
I get a underspecified actual parameters (0x23 - 0x2 - 0xd) error

The fork function, however, cannot take more than one input parameter…

---

## [Reply #11] Julian (@Julian)
*Posted: 2025-02-27T06:23:44.772Z*

That’s not how I meant it, I try to explain better:  
You need 3 functions, one without input parameters, the others with the input parameters. I’ll list them in calling order:  
StartAsyncTask(ML\_STAR):  
![image](images/5603_001_26660031b8a6ab7c3e5f7bcde6074834b473e95a.png)

This starts the helper as parallel task. The helper fetches the required paramters and calls the actual function (which can also be in a different smt, e.g. on layer 3).  
\_Helper\_PerformDAsync():  
![image](images/5603_002_287052b8a3199aadece49052828b0a6baead7035.png)

Function that’s called from the helper and in which you can use the STAR steps:  
![image](images/5603_003_4cb1a2e8db96759530407242d937b0a085e0133e.png)

I hope this explains it better

---

## [Reply #12] Martin (@Martin)
*Posted: 2025-02-28T09:12:18.610Z*

This was perfectly explained and should actually work, but I still get a bad argument (0x23 - 0x1 - 0x34) error in the line where I want to call the ML\_STAR function (no matter if it is a firmware command or a LoadCarrier (single step) function). Did you try calling an ML\_STAR function on your computer?

---

## [Reply #13] Julian (@Julian)
*Posted: 2025-02-28T11:53:04.828Z*

I have tried it, yes. My method:  
![image](images/5603_001_ac093ac4c4a8bc49c8c2b7e09d81ce9b48510617.png)  
Cooresponding smt functions in order of calling:

Starter(ML\_STAR) //device as input parameter  
![image](images/5603_002_5fe8af8d6a193526a358df5bfb404229449a837b.png)

Helper() //no input parameter  
![image](images/5603_003_3fc440f3ddca5ec7a628dee86114ad9455c5b9c7.png)

ActualFunction(ML\_STAR) //device as input parameter  
![image](images/5603_004_c7201fcfff8dd1c52f8011c936a53cc00ba6a676.png)

If you are getting the “underspecified paramters” error, there is still a bug where you try to call a function without passing the correct amount of parameters.

---

## [Reply #14] Martin (@Martin)
*Posted: 2025-02-28T12:59:15.868Z*

ooops, indeed I had a little bug in my code, not visible in the trace files ![:smiley:](https://labautomation.io/images/emoji/twitter/smiley.png?v=12 ":smiley:")

Awesome work, thank you a lot for your patient support!

---
