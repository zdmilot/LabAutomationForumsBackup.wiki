# Searching for library files in the incorrect folder

- **Topic URL:** https://labautomation.io/t/searching-for-library-files-in-the-incorrect-folder/7283
- **Topic ID:** 7283
- **Total Posts:** 5

---

## [Question #1] Henrik Vestin UBB (@henrikvestin_ubb)
*Posted: 2026-02-11T13:05:17.853Z*

I’m currently in the process of pre-validating/bugfinding a method. And figured I would be prudent and keep the files separate and chose to into a folder named /for\_testing/ with subfolders named Method, Library and Labware respectively.  
But at runtime the method starts spitting out these errors “2026-02-11 13:40:12> SYSTEM : Analyze method - progress; C:\Program Files (x86)\HAMILTON\Library\HSLMETEDLib.hs\_(65) : error 1303: identifier ‘FormatErrorLocation’ has already been defined”  
For some reason Analyze seems to check the files in the “./Library/”-folder instead of “./for\_testing/Library/”.  
Anyone got an idea why this is the case?

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2026-02-11T15:19:41.244Z*

Hi [@henrikvestin\_ubb](/u/henrikvestin_ubb) ,

**HSLMETEDLib.hs\_** is a default library that many functions utilize in the background. Such as the ML\_STAR commands. There can only be one instance of this kind of library loaded.

Did you copy all of the libraries into the for\_testing folder? If so, what can happen is VENUS will search for the libraries within the default directories and can get confused if it finds the same name in multiple locations. This is because libraries are loaded into the method as relative paths and can be referenced inside other libraries with the full path leading to two instances trying to load.

To prevent this kind of error, I would strongly recommend not using a temporary folder for methods/libraries and instead utilize function protection and file validation.  

[![image](images/7283_001_324a9c4c6d376190b07a053fde6d4e7ae5440fbb.png)

image513×135 3.49 KB](images/7283_001_324a9c4c6d376190b07a053fde6d4e7ae5440fbb.png "image")

---

## [Reply #3] Henrik Vestin UBB (@henrikvestin_ubb)
*Posted: 2026-02-13T14:10:33.329Z*

Thank I’ll try out function protection.

My reasoning to import the method and libraries to a testing\_folder was because I have refactored a couple of custom HSL-functions and didn’t want to these to mess with the ones already there.

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2026-02-13T14:37:28.582Z*

Hi [@henrikvestin\_ubb](/u/henrikvestin_ubb) ,

As long as the namespace and file name of the library are changed (for the customized libraries), then you won’t run into any issues.

[![image](images/7283_001_3df4535380caa37ff991e93c950f301bac13d9f0.png)

image573×282 11.1 KB](images/7283_001_3df4535380caa37ff991e93c950f301bac13d9f0.png "image")

---

## [Reply #5] Henrik Vestin UBB (@henrikvestin_ubb)
*Posted: 2026-02-13T17:50:32.010Z*

During testing that will work just fine, thanks for the tip.

---
