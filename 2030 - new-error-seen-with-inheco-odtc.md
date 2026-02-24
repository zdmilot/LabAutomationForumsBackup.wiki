# New Error seen with Inheco ODTC

- **Topic URL:** https://labautomation.io/t/new-error-seen-with-inheco-odtc/2030
- **Topic ID:** 2030
- **Total Posts:** 4

---

## [Question #1] Jackson (@HamiltonUser)
*Posted: 2023-08-21T20:39:08.710Z*

Today one of our STAR operators came to me with an error that happened during a PCR on the Inheco On Deck Thermocycler.

The error happened towards the end of the PCR, and resulted in the method aborting. It is not an error I have seen on either the STAR or the STARlet beore (both of our instruments are equipped with Inheco ODTCs).

The initial error reads:

SYSTEM : Execute method - error; An error occurred while running Vector. The error description is: C:\Program Files (x86)\HAMILTON\Library\Inheco ODTC\Inheco ODTC.hsl(1720) : mscorlib : StartIndex cannot be less than zero. Parameter name: startIndex (0x23 - 0x2 - 0x39) ,  
2023-08-21 15:24:50> LIBRARY: Inheco ODTC : ReadActualTemperature - complete with error; Unhandled exception in dll or dll missing!  
2023-08-21 15:24:50> USER : Trace - complete; ERROR:: Get Temperature0SiLA message ‘in Simulation’ received by device 1  
2023-08-21 15:24:50> SYSTEM : Method has been aborted by the method - complete;

This method has been run many times before, including the PCR during which the method errored out and aborted… I can’t seem to wrap my head around what this error message means, why it happened, or how we can avoid it moving forward. Any help would be greatly appreciated!!

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-08-21T21:22:40.851Z*

This error occurs when a command is sent to the ODTC to query the temperature while a script is not currently being executed on the device.

Without any familiarity as to your method/protocol, I cannot comment as to why this occurred on this run and not prior runs. Have there been any recent programming changes?

To further troubleshoot I would need to review the run trace, along with the method .pkg. If you don’t have access to a URL-based fileshare option (eg. DropBox), you can use the [Hamilton file share user content temp folder.](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Shared%20Files%20-%20Temp&mode=grid)

Thanks.

-Nick

---

## [Reply #3] Jackson (@HamiltonUser)
*Posted: 2023-08-22T16:18:42.474Z*

Thanks for the reply Nick! Would it be possible to communicate further via email?

We’re RTP based as well and our STARlet ODTC has just gone down today as well with different error messages than what we’re seeing on the STAR, along with a mid-run blinking red light. Not really sure what is going on over here but no, no programming changes have been made since the last time these methods were run!

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-08-22T16:22:24.535Z*

I will DM you for further assistance. Thanks.

-Nick

---
