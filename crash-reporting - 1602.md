# Crash reporting

- **Topic URL:** https://labautomation.io/t/crash-reporting/1602
- **Topic ID:** 1602
- **Total Posts:** 5

---

## [Question #1] ckz (@ckz)
*Posted: 2023-05-31T15:01:40.528Z*

Is there a sublibrary or other means of documenting when crashes occur? The tracefile will record it as some error, but what I’m looking for is something that captures what physically happened in the crash, e.g. attachment = MPH, movement = left, location = track 44, timestamp, method name, method step (line # maybe). Does anything like this exist?

---

## [Reply #2] Gareth Price (@Gareth)
*Posted: 2023-05-31T20:21:45.572Z*

You could look at the HxUSB files that contain the firmware instructions/responses? But I think it might be hard to do that online, you’d probably have to do that after the run was aborted.

Otherwise, you could have a look at the error package, which gives you access to the Err object, but not entirely sure that will give you too much more than what the trace gives you.

---

## [Reply #3] Stefan Golas (@Stefan)
*Posted: 2023-06-01T13:04:50.966Z*

Firmware will give you a lot of information when you combine information in the command with information in the error-coded response. It would have to be parsed to determine object references like tracks, plates positions etc. It will give you xyz coordinates that can be matched to tracks.

Method name could probably be extracted from logs, perhaps with some library. Line numbers I am the least confident these could be determined programmatically without explicitly logging them for each command.

I imagine a solution could be pieced together from many different data sources.

---

## [Reply #4] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-06-01T15:40:47.306Z*

Hi [@ckz](/u/ckz),

Unfortunately, we do not have a standardized library to report out the information as you request, but as others have said on this thread, it is possible to extract and calculate much of this information at runtime.

1. For method name, you’ll want to use the default HSLTrcLib library, which contains the command 'TrcGetMethodName"

![image](images/1602_001_5970644b8a18a8e15ca614dbdd71b405fafbd14e.png)

2. For timestamp, you can use the default HSLTimLib library, which contains commands for retrieving the Date and Time

![image](images/1602_002_b06d3276699da70111652e41f1da2187899eb38a.png)

3. For remaining information, you will need to use a combination of the default HSLMlStarStepReturnLib library and your own calculations. You can download a package file with an example of how to use the Step Return library [here](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Methods%2FExample%20-%20StepReturn_GetLLandVol.pkg&mode=grid&download=1). This library works by taking the bound Step Return data string from an instrument step, and extracting the relevant info. To get this Step Return data string, right-click on any ML\_STAR command in your method and select “Bind Return Values…”, then assign variables to the data you want (library uses “Step recovery details”).

[![image](images/1602_003_db7ecfe153ddd1ebde026b2cd2f4768d4c207637.png)

image753×151 15.6 KB](images/1602_003_db7ecfe153ddd1ebde026b2cd2f4768d4c207637.png "image")

Let me know if you have any questions.

Thank you,  
Dan

---

## [Reply #5] ckz (@ckz)
*Posted: 2023-06-15T14:19:46.104Z*

Thanks Dan and everyone for your input!

---
