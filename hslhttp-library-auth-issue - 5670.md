# HSLHttp Library Auth Issue

- **Topic URL:** https://labautomation.io/t/hslhttp-library-auth-issue/5670
- **Topic ID:** 5670
- **Total Posts:** 8

---

## [Question #1] Tarun Chapman (@theonetruenerd)
*Posted: 2025-03-06T09:09:28.423Z*

Hi all, I was wondering if anyone else has had issues with authentication on the Http library? I’m attempting to connect to the Benchling API; the same credentials/command works perfectly in python but I keep getting auth issues when I try to use it in venus - both with basic and bearer auth. Has anyone seen this before and has a fix?

Thanks

---

## [Reply #2] John (@Kastronaut)
*Posted: 2025-03-06T16:03:19.703Z*

What’s your exact error? 403 or 401 or something?

---

## [Reply #3] Tarun Chapman (@theonetruenerd)
*Posted: 2025-03-10T12:49:12.939Z*

Doesn’t give me a standard error code as far as I can see; the trace result is as follows:

`Response Status Code: 0 2025-03-05 15:14:26> HSLHttp : HttpPOST - progress; Response Content: System.Net.Http.HttpRequestException: An error occurred while sending the request. ---> System.Net.WebException: The underlying connection was closed: An unexpected error occurred on a send. ---> System.IO.IOException: Authentication failed because the remote party has closed the transport stream. at System.Net.TlsStream.EndWrite(IAsyncResult asyncResult) at System.Net.PooledStream.EndWrite(IAsyncResult asyncResult) at System.Net.ConnectStream.WriteHeadersCallback(IAsyncResult ar) --- End of inner exception stack trace --- at System.Net.HttpWebRequest.EndGetRequestStream(IAsyncResult asyncResult, TransportContext& context) at System.Net.Http.HttpClientHandler.GetRequestStreamCallback(IAsyncResult ar) --- End of inner exception stack trace ---`

---

## [Reply #4] werther_cl (@werther_cl)
*Posted: 2025-03-17T19:33:03.621Z*

have you resolved the problem yet?

SetAuthenticationr in HSLHttp supports basic auth and bearer token:  
HSLHttp::Authentication\_None  
HSLHttp::Authentication\_Basic  
HSLHttp::Authentication\_BearerToken

we have our own server and bearer token for auth, so we just set the i\_auth to be “HSLHttp::Authentication\_BearerToken”, and set bearer token for the i\_passwordOrToken.

I have never used benching API, but the documentation shows it’s just typical basic auth or bearer token.

![](images/5670_001_30574c0b42d74b918756edf8afff65a8e21d8255.png)
[Benchling](https://docs.benchling.com/docs/authentication)

![](images/5670_002_6fdd5c195228e13341af508eac0fb858f01e6020.png)

### [Authentication](https://docs.benchling.com/docs/authentication)

Authentication Methods

---

## [Reply #5] Tarun Chapman (@theonetruenerd)
*Posted: 2025-03-18T09:40:37.099Z*

Problem hasn’t been resolved, and I tried doing both bearer token and basic auth as you’ve described/as described in the benchling API

---

## [Reply #6] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-03-18T16:30:25.561Z*

Hi [@theonetruenerd](/u/theonetruenerd),

What version of the Http Library are you using? According to some internet research, the error you received “Authentication failed because the remote party has closed the transport stream” is almost guaranteed to be due to a Security Protocol Type mismatch (i.e. SSL/TLS). Depending on the version of Http library in use, the Security Protocol Type is either being set directly in the library itself or being pulled from your PC, and is likely too low for Benchling’s requirements.

Thank you,  
Dan

---

## [Reply #7] Tarun Chapman (@theonetruenerd)
*Posted: 2025-03-20T14:01:03.778Z*

v2.6, which according the library HSL changelog should have support for TLS 1.2, which should be compatible with Benchling as far as I can see. Having said that, I can’t see which version of TLS the object itself is actually using, only that the HSL changelog says it has been updated to use TLS 1.2

---

## [Reply #8] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-03-20T20:07:12.943Z*

Hi [@theonetruenerd](/u/theonetruenerd),

I would suggest switching to the HSLHttp Library v2.7, which was updated to use the Security Protocol set by the OS rather than a static protocol. It can be downloaded at this [link](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FHamilton%20HSLHttp%20Library%20Installer%20Version%202.7.zip&mode=grid). It also wouldn’t hurt to check what level of protocol your Python script is using as that may shed some light on what’s needed.

Thank you,  
Dan

---
