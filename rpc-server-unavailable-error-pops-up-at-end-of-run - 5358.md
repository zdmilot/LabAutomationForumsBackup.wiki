# "RPC Server Unavailable" error pops up at end of run

- **Topic URL:** https://labautomation.io/t/rpc-server-unavailable-error-pops-up-at-end-of-run/5358
- **Topic ID:** 5358
- **Total Posts:** 4

---

## [Question #1] bryank (@bryank)
*Posted: 2025-01-09T19:05:00.051Z*

Using Venus 4.5. Hi, recently at end of a run a “Hamilton Method Error” dialog will pop up with:

An error occurred while running vector.  
The error description is:  
The RPC server is unavailable.  
(0x28 - 0x1 - 0x0).

Looking at the trace log there are no errors. We’re no doing anything unusual in the method, just standard operations. As a recent addition we *are* using the HSLHttp library and are running HSLHttp::Release as a clean up step at the end but I can see in the trace log this executes successfully.

Has anyone seen this?

UPDATE: We also started using TADM recently

---

## [Reply #2] bowlineknot (@bowlineknot)
*Posted: 2025-01-09T20:01:58.610Z*

It’s an annoying pop up that doesn’t affect our runs. To fix the issue you need to restart the RPC server and we had to get our IT involved to do that and make the error go away.

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-01-09T20:11:06.717Z*

The RPC Server is a Windows application that VENUS (and other programs) utilize.

There are some resources online to help diagnose and instruct on how to restart the service:

![](images/5358_001_bb42efc2a5faf60d193a5138d8a1a745c6f35920.png)
[Auslogics Blog | Tips to Diagnose & Resolve Computer Issues – 18 Jan 24](https://www.auslogics.com/en/articles/fixing-the-rpc-server-is-unavailable-error-in-windows/#restart-the-rpc-server "05:46PM - 18 January 2024")

![](images/5358_002_0872abd2750b028d5a1831cf724b6302d983ec36_2_683x500.jpeg)

### [[FIXED] How to Fix “The RPC Server Is Unavailable” Error in Windows 10?](https://www.auslogics.com/en/articles/fixing-the-rpc-server-is-unavailable-error-in-windows/#restart-the-rpc-server)

Although not that common, “The RPC server is unavailable” error may strike at the most inopportune moment, disrupting your work or PC enjoyment. But worry not, we’re here to help.

Est. reading time: 6 minutes

---

## [Reply #4] bryank (@bryank)
*Posted: 2025-01-09T21:35:52.470Z*

Thanks for the replies! Putting a few second delay timer before the HSLHttp::Release seems to have made that popup/error go away. May be coincidental…there is more testing to do.

---
