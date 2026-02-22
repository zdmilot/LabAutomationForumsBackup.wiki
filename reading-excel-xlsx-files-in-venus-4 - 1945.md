# Reading Excel .xlsx files in Venus 4

- **Topic URL:** https://labautomation.io/t/reading-excel-xlsx-files-in-venus-4/1945
- **Topic ID:** 1945
- **Total Posts:** 5

---

## [Question #1] Claire Greenwood (@ClaireGreenwood)
*Posted: 2023-08-04T10:24:29.838Z*

Hi all,

Does anyone know of a way to use the File: Open / Read commands with an .xlsx file rather than the older .xls format in Venus 4? Currently my users need to manually save their file in .xls format, which is an extra step I’d rather remove!

Thanks for your help!

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-08-04T13:33:55.076Z*

Hi Claire,

In VENUS 4 (and earlier versions of VENUS), the file:open step doesn’t natively support default connection to .xlsx files, but you can programmatically save the original .xlsx file as a converted .xls ‘copy’ using VENUS to save the extra step when preparing for the run.

Using the [HSL XSL Converter library](https://download.hamiltonsupport.com/wl/?id=lFzZpPLGpVVQjFS83haC1KxNHBUaBhyb) you can generate a version of the file to .xls prior to calling the file:open step.

[![image](images/1945_001_5f71a20087f43266e68d355bd9fefeeefeed8b2b.png)

image909×230 7.68 KB](images/1945_001_5f71a20087f43266e68d355bd9fefeeefeed8b2b.png "image")

You may already be aware, but native .xslx support was added for file:open to VENUS as of VENUS 5. If you upgrade in the future, the above workaround would no longer be necessary.

Thanks.

-Nick

---

## [Reply #3] Claire Greenwood (@ClaireGreenwood)
*Posted: 2023-08-07T10:23:33.410Z*

Hi Nick,

Thanks for the speedy reply, this is exactly what I was looking for! I’m still having some issues with the conversion; I think this is because my .xlsx contains formulae/conditional formatting which are not compatible with Excel 97 - 2003 .xls. If I come across anything useful during troubleshooting I’ll post it here in case it’s useful for others using this library.

Looking forward to a future upgrade to Venus 5 to bypass all this!

Thanks,

Claire

---

## [Reply #4] John Hamann (@3uLdispense)
*Posted: 2023-09-18T22:53:15.938Z*

I’m a bit late, but I was able to use connection strings to access modern excel files in Venus 2:

[Venus Database Integrations (Connection string for remote Postgres?) - Hamilton (Venus) - Lab Automation Forums (pylabrobot.org)](https://forums.pylabrobot.org/t/venus-database-integrations-connection-string-for-remote-postgres/1537)

---

## [Reply #5] Claire Greenwood (@ClaireGreenwood)
*Posted: 2023-09-19T09:24:59.320Z*

That’s useful to know for the future, thanks for sharing!

---
