# Syntax error after adding HSLAppsLib to method

- **Topic URL:** https://labautomation.io/t/syntax-error-after-adding-hslappslib-to-method/7130
- **Topic ID:** 7130
- **Total Posts:** 11

---

## [Question #1] Hans-Otto (@yunghans)
*Posted: 2026-01-15T14:48:37.121Z*

Hello everyone,

I get a syntax error when adding HSLAppsLib to a method which I am currently developing. When I remove the library I can run the method without problems.  
When I perform a syntax check on the method I get 0 errors.

I have used the library in other methods and it works just fine there.

See this screenshot for more information:  
up left: HSLAppsLib  
down left: location/file path of HSLAppsLib  
up right: old method with HSLAppsLib working fine  
down right: new method with HSLAppsLib throws syntax error (0x23 - 0x2 - 0x35) → removing the library fixes the problem, but I think I need it → checking the hsl-code for syntax errors shows 0 errors  

[![image](images/7130_001_2b4e55ce364b34af08ca6a7cfc0102712d4822e8_2_690x388.png)

image2560×1440 253 KB](images/7130_001_2b4e55ce364b34af08ca6a7cfc0102712d4822e8_2_690x388.png "image")

Has anyone ran into something similar?  
I see the extra whitespace btw, but removing it does not change the situation.

Best wishes  
hans-Otto

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2026-01-15T15:10:01.034Z*

Hi [@yunghans](/u/yunghans),

Even though the run does not proceed, there should still be a trace file generated which shows the specifics of the file/location where the syntax error is occurring. If you can share that file, or a screenshot from the Run Control, that will assist in determining the error’s cause.

Thank you,  
Dan

---

## [Reply #3] Hans-Otto (@yunghans)
*Posted: 2026-01-15T15:12:28.483Z*

Nja, there is not really much in the trace-file (apart from the get serial number?):  
2026-01-15 15:37:06> SYSTEM : Analyze method - start; Method file C:\Program Files (x86)\HAMILTON\Methods\Diakonhjemmets\_JH70\Forskningsmetoder\4bOHC\4bOHC.hsl  
2026-01-15 15:37:06> Microlab® STAR : Communication - progress; Connection to instrument is created.  
2026-01-15 15:37:08> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\AppsLibrary\HSLAppsLib.hsl(881) : error 1303: identifier ‘GetSerialNumber’ has already been defined  
2026-01-15 15:37:08> SYSTEM : Analyze method - error; An error occurred while running Vector. The error description is: Method contains syntax errors (0x23 - 0x2 - 0x35) ,  
2026-01-15 15:37:08> SYSTEM : Analyze method - complete with error;  
2026-01-15 15:37:11> SYSTEM : File checksum - written; $$author=Micromass$$valid=0$$time=2026-01-15 15:37$$checksum=9e205ca8$$length=138$$

Since I just want to get the barcode I found another approach which might be usefull for other users out there in the future:  

[![image](images/7130_001_4bdaecb9f0e97bf85e16cfcf155e82419b43aaab.png)

image700×354 29.8 KB](images/7130_001_4bdaecb9f0e97bf85e16cfcf155e82419b43aaab.png "image")

Still interested in finding out why I can’t add the library in new method though.![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=14 ":slight_smile:")

---

## [Reply #4] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2026-01-15T15:23:28.565Z*

![](images/7130_001_966_2.png) yunghans:

> (x86)\HAMILTON\Library\AppsLibrary\HSLAppsLib.hsl(881) : error 1303: identifier ‘GetSerialNumber’ has already been defined

This is the information we’re looking for, as it tells us that the function having an issue is GetSerialNumber, which is being defined in more than one location. Based on what I’m seeing in the HSL file images, it’s likely the NordicTools library, which is the only one I am unfamiliar with. Can you share a screenshot of the library references in “NordicTools.hs\_”?

Also, looking at the HSLAppsLib, the GetSerialNumber function exists outside the APPSLIB namespace, so it’s possible that another library has a function with the same name (also likely outside a namespace) which would interfere.

---

## [Reply #5] Hans-Otto (@yunghans)
*Posted: 2026-01-15T15:36:28.490Z*

Thanks for the quick and informative reply, Dan!

I will provide a screenshot of the library references in the NordicTools library when I’m back at work.  
The Nordics library is provided by Hamilton Nordics btw. (might seem obvious though).

Ok so basically different libs have a function with the same name and that is (obviously ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=14 ":slight_smile:") ) not allowed?

---

## [Reply #6] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2026-01-15T15:52:12.672Z*

Two different libraries are allowed to have a function with the same name, but only if at least one of those functions is wrapped into a namespace with a different name. The reasoning for this is the namespace tags a prefix to the function’s name, giving a unique identifier that separates it from other functions with the same name. My guess is that NordicTools also has a GetSerialNumber function which lives outside the NordicTools (or similar) namespace.

To best envision this, the HSLAppsLib has a namespace called APPSLIB, seen below:  
![{938117EF-CEEF-4932-8649-B010292F87E6}](images/7130_001_1198854543d0dd1d808b489e2002f7e048602099.png)  
If the ‘GetSerialNumber’ function were wrapped into this namespace, then when it gets analyzed at runtime, it would be seen as ‘APPSLIB::GetSerialNumber’. Since the library does not include it in the APPSLIB namespace, the analyzer sees it as ‘GetSerialNumber’. This means another library exists that is being referenced by a this method in which the ‘GetSerialNumber’ function lives outside any namespace, so it gets analyzed as ‘GetSerialNumber’, causing the error.

To take this one step further, a library can contain more than one namespace, and two functions with the same name can exist in the same library, as long as they are wrapped into different namespaces.

Thank you,  
Dan

---

## [Reply #7] Patrick (@PatrickM)
*Posted: 2026-01-15T16:01:11.313Z*

It’s very likely that the Nordics library is already using the AppsLib or another library that uses GetSerialNumber, which causes a conflict. This is a general problem with “catch-all” libraries/frameworks, which is why they should rarely be used by people outside of the organisation that has created them. Not because they are bad, but there are very often unspoken or barely documented rules for using them that leave these organisations not as easy as the libraries themselves.

As a general rule: You never need the AppsLib. Not because it is bad, but because it is a collection of functionalities from other libraries, an attempt to combine frequently used functions in one place. So any function will have an equivalent in another library.

Your solution is quite good, the VectorDbTracking library has loads of functionalities for barcoding (you can also look up labwares by their barcodes with it). If you are only interested in the barcode of a labware (or container) within a known sequence, you could also use GetLabwareBarcode from the LabwareState library, which is a default Venus library.

---

## [Reply #8] Hans-Otto (@yunghans)
*Posted: 2026-01-16T09:09:01.591Z*

Thank you and [@PatrickM](/u/patrickm) for the detailed reply, very informative!

Here is the screenshot:  

[![image](images/7130_001_bbbd36651c4794e1f1349afcfa83f7dbf28a4ed3_2_690x183.png)

image2228×594 50.3 KB](images/7130_001_bbbd36651c4794e1f1349afcfa83f7dbf28a4ed3_2_690x183.png "image")

---

## [Reply #9] Hans-Otto (@yunghans)
*Posted: 2026-01-16T09:13:19.244Z*

GetSerialNumber from HSLAppsLib:  

[![image](images/7130_001_2e01ee9a9f8a1292d8b8edef8147f53e158a919a.png)

image784×554 9.55 KB](images/7130_001_2e01ee9a9f8a1292d8b8edef8147f53e158a919a.png "image")

---

## [Reply #10] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2026-01-16T14:26:47.230Z*

Hi [@yunghans](/u/yunghans),

These screenshots confirm that the GetSerialNumber function in the HSLAppsLib does exist outside the APPSLIB namespace, however, they don’t confirm that another copy of the function exists in NordicTools (though it could still exist either in the .hsl or .hsi files or futher into the .hs\_ file). You could make modifications to either library by moving the GetSerialNumber function into the main namespace, putting it into its own namespace, or deleting the function, but any of these options would cause issues in which the libraries are currently added and the GetSerialNumber function is being used. It also risks potential library version overwriting in the future with method import/exports. As such, the recommended course of action would be to avoid using NordicTools and AppsLib in the same method or its dependencies.

Thank you,  
Dan

---

## [Reply #11] Pascal Houtzager (@Pascal)
*Posted: 2026-01-19T08:37:00.012Z*

[@yunghans](/u/yunghans)

[![image](images/7130_001_847814b904d471df893a702f0d9ce25010aad76d.png)

image557×255 14.4 KB](images/7130_001_847814b904d471df893a702f0d9ce25010aad76d.png "image")

Works on both Vantage and STAR platform. For the vantage you need to reformat to the correct parameter (#### and parameter AM1CORI"

Those Apps libraries are nice, but most of the time it’s just something that is by default in the toolbox that you get with Venus.

---
