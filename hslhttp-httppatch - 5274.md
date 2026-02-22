# HSLHttp::HttpPATCH

- **Topic URL:** https://labautomation.io/t/hslhttp-httppatch/5274
- **Topic ID:** 5274
- **Total Posts:** 16

---

## [Question #1] Kyle (@KAVIV)
*Posted: 2024-12-18T16:30:25.059Z*

I am using Venus to update compounds in our ELN (Signals) as they are changed in Vantage.  
I have installed the HSLHttp library and received valid GET and POST responses. However, the request I need to call on the Signals side is a PATCH and I could not find a HSLHttp::HttpPatch option.

**Is there a way too call a PATCH request in Venus (or HSL)?**

And if not, does anyone know a workaround?

Thanks!

---

## [Reply #2] Stefan Golas (@Stefan)
*Posted: 2024-12-18T17:53:37.703Z*

A patch request is the same as a put request that only updates part of a resource’s state. You could try transferring the entire resource state with a put request if that is supported by HSLHttp

---

## [Reply #3] Kyle (@KAVIV)
*Posted: 2024-12-18T18:21:48.109Z*

Hi Stefan,

Thank you!  
There is a GET and a PATCH for this request. The PATCH is not in the same format as the GET response (just tried that) and there is no documentation about updating the entire schema. I’ve tried using POST and PUT methods to send the requests but both respond with 404.

[![image](images/5274_001_9c3279d9afa5d5082467fd039a4b3c829309f1b7_2_690x17.png)

image1481×37 12.3 KB](images/5274_001_9c3279d9afa5d5082467fd039a4b3c829309f1b7_2_690x17.png "image")

Is there a way to clone a PUT in HSL but just change the PUT to PATCH?  
Or is there any other Http req libraries that contain a PATCH?

Thanks!

---

## [Reply #4] Stefan Golas (@Stefan)
*Posted: 2024-12-18T18:45:49.733Z*

I dont have the HSLHttp library in front of me but theres a chance it relies on compiled binaries which would make it hard to add extra request types.

Best work around i can think of is having an external program that can make PUT requests and sending data from Venus to that such as via a csv file

My go-to would be using the requests library in Python. You could probably spin something up with ChatGPT very quickly.

---

## [Reply #5] Kyle (@KAVIV)
*Posted: 2024-12-18T18:47:59.299Z*

That was my backup, but would have liked to keep it all local.  
OK I’ll see what our IT will let me do!

Thanks!

---

## [Reply #6] Gareth Price (@Gareth)
*Posted: 2024-12-20T10:00:55.637Z*

Looking at the library it seems [@WillTurman](/u/willturman) created HSLHttp - maybe he could advise you on whether the .dll has PATCH functionality that isnt used in the HSL interface…

---

## [Reply #7] Gareth Price (@Gareth)
*Posted: 2024-12-20T10:06:45.616Z*

Decompiling the .dll shows that there isn’t a PATCH function, but you could probably write your own and compile a new version. I’ve attached the PUT function so you can see how its built.

[![image](images/5274_001_2a75028b2ea2f934d189a38cb23284acf9a11397.png)

image726×680 24.3 KB](images/5274_001_2a75028b2ea2f934d189a38cb23284acf9a11397.png "image")

  
![image](images/5274_002_e96b7edb4ea5c53a0676056f1105fe99d0ba8542.png)

---

## [Reply #8] Stefan Golas (@Stefan)
*Posted: 2024-12-20T17:52:54.618Z*

How do you decompile and recompile like that? Visual Studio?

---

## [Reply #9] Kyle (@KAVIV)
*Posted: 2024-12-20T18:49:43.227Z*

Thank you Gareth! Super helpful! I might try and be dangerous here to prevent a blind call via shell cURL. Thanks again!

---

## [Reply #10] Huajiang Wei (@Huajiang)
*Posted: 2024-12-21T02:35:18.404Z*

ILSpy

---

## [Reply #11] Gareth Price (@Gareth)
*Posted: 2024-12-23T10:47:56.170Z*

If it is a .NET compiled DLL, you can use dotPeek. Its made by JetBrains. ILSpy is another one!

---

## [Reply #12] zachary.milot (@zachary.milot)
*Posted: 2024-12-30T05:41:20.984Z*

![](images/5274_001_78_2.png) Gareth:

> ILSpy

I absolutely stand behind this, it’s a fantastic tool! Depending on the library complexities and dependencies you can sometimes modify the code (you might have to de/reregister depending) to add modifications you might need.

Just be careful as this is definitely out of the scope of device warranties if you are working with any device libraries!

---

## [Reply #13] Will Turman (@WillTurman)
*Posted: 2025-01-21T04:43:12.725Z*

I didn’t include support for the HTTP PATCH method into the HSLHttp library, but only because it was one of the more esoteric HTTP methods and I never had a use case for it.

That said, I haven’t touched that code since I was at Hamilton ~5 years ago and am unsure if it has been updated since then. I imagine some of these tools for working with APIs in Venus are due for some TLC at this point.

---

## [Reply #14] Kyle (@KAVIV)
*Posted: 2025-01-21T13:50:27.853Z*

Thanks Will,  
Great background

Makes sense to me. I agree that PATCH was not a very common verb, especially 5 years ago. It has gained much popularity since then and for the integration I’m using it is required (there is no POST option, server rejects all non-PATCH requests to the URL).

I worked around using Shell to make a cURL PATCH request, but this is indirect and not best practice. I echo that this library is overdue for some upgrading, especially given how common HTTP requesting is with nearly all forms of integration.

Happy to serve as Voice of Customer if needed!  
Kyle

---

## [Reply #15] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-01-21T14:07:37.852Z*

Hi all,

Will’s library is now formally maintained by our SW department. If you could prepare a list of functions with needed input/outputs, I can request further development.

Thank you,

Eric

---

## [Reply #16] Kyle (@KAVIV)
*Posted: 2025-01-22T21:36:32.057Z*

Thanks Eric,

The main thing I need is an additional function (“PATCH”). It would have same input/outputs as the existing “POST” function. A way to set headers, send a body, and receive the response. This is all included and works properly in the “POST” request. I really just need that verb to be sent.

---
