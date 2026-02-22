# Venus API and access to run State from Legacy Run Control

- **Topic URL:** https://labautomation.io/t/venus-api-and-access-to-run-state-from-legacy-run-control/6819
- **Topic ID:** 6819
- **Total Posts:** 6

---

## [Question #1] Yass (@Yass)
*Posted: 2025-11-05T15:21:11.711Z*

Hi,

I have a naive question : I’m running Venus 6.3.2 on a Vantage and I want to know if there’s a way to query the run state during a run that is started with the Venus Run Control (currently legacy run control). Our goal is to monitor the state of the run with an external application and do further actions based on it, but I don’t want to redevelop a run control interface to load / run the method via the API.

My crude guess was that since the Vantage is connected by IP and not USB it was possible to monitor the run state using the API.

Thanks for your help,

---

## [Reply #2] Xianghua (@Xianghua)
*Posted: 2025-11-05T21:22:55.663Z*

I am also interested in the Venus API.

My current implementation polls the Hamilton Run Control status by using user32.dll functions (like FindWindow and GetWindowText) to retrieve text from its status window handle.

---

## [Reply #3] Huajiang Wei (@Huajiang)
*Posted: 2025-11-06T00:49:04.223Z*

Legacy run control is an ActiveX control, you can embed it in your application to load/run method (pause/resume/abort), and also get status with its functions.

---

## [Reply #4] Yass (@Yass)
*Posted: 2025-11-06T12:58:48.164Z*

Thank you so much, I was indeed able to retrieve the status from the window handle. Unfortunately this one doesn’t have the same level of detail as the API (like knowing when an error is ongoing and require user interaction).

---

## [Reply #5] Xianghua (@Xianghua)
*Posted: 2025-11-08T19:44:48.328Z*

Using the API is definitely the first choice. Have you found the best solution yet?

If not, I’ve made some attempts to capture the pop-up message boxes using User32 and GCHandle functions. This approach allowed me to retrieve the error information from the message box.

[![Query Run Status via Windows Handle - Test](images/6819_001_464942bd11711c0158af8cde0fbee1c959885ec0_2_690x370.png)

Query Run Status via Windows Handle - Test1916×1028 142 KB](images/6819_001_464942bd11711c0158af8cde0fbee1c959885ec0_2_690x370.png "Query Run Status via Windows Handle - Test")

---

## [Reply #6] Alvaro (@AlvaroCuevas_Hamilton)
*Posted: 2025-11-11T15:36:23.481Z*

Hi Yass,  
the legacy Run Control (HxRun.exe) is a self-contained process and doesn´t have an interface to access to the run status.

Possible workarounds:

- Use another application to monitor if HxRun.exe process is running in the Windows tasks— (Note: this will not confirm that a system is busy or idle, just that the HxRun application is open)
- From your method, add commands at the beginning, at the end and in the ‘OnAbort’ tab that send a signal to your external application to indicate that a new run is active. This could be a file in a shared folder, calling an executable, or sending an HTTP request to a server.

---
