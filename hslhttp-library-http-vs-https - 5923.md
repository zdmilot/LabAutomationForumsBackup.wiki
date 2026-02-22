# HSLHttp library http vs. https

- **Topic URL:** https://labautomation.io/t/hslhttp-library-http-vs-https/5923
- **Topic ID:** 5923
- **Total Posts:** 2

---

## [Question #1] Martin (@Martin)
*Posted: 2025-04-24T11:50:20.397Z*

Hi all,

I am currently testing the HSLHttp library for the first time in order to receive data directly from our LIMS. The LIMS offers a SOAP API which should be fine because the HSLHttp library supports xml.

However, we need to work with encrypted messages, but I am not sure if the HSLHttp library also works with https urls. Does it? Or is there another library which can be used instead?

Thanks for your help in advance  
Martin

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-04-24T17:29:22.371Z*

Hi [@Martin](/u/martin),

The HslHttp Library does work with https URLs as well. The demo method that gets installed alongside the library has some examples of calls to https clients.

Thank you,  
Dan

---
