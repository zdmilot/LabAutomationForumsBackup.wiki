# VectorCustomDialogs.dll Error

- **Topic URL:** https://labautomation.io/t/vectorcustomdialogs-dll-error/3032
- **Topic ID:** 3032
- **Total Posts:** 5

---

## [Question #1] Mason (@MasonDuran)
*Posted: 2024-02-22T14:47:48.866Z*

Hello,

I have downloaded the VectorCustomDialogs Library and successfully used some custom dialogs on one PC. However, when I try to initialize the the Custom Dialogs library a different PC I get the following error:

“2024-02-22 09:30:23> LIBRARY: VectorCustomDialogs : Initialize - start; >> Start >> load comvisible library  
2024-02-22 09:30:23> SYSTEM : Execute method - error; An error occurred while running Vector. The error description is: C:\Program Files (x86)\HAMILTON\Library\VectorCustomDialogs\VectorCustomDialogs.hsl(533) : Invalid class string (0x23 - 0x2 - 0x39) ,  
2024-02-22 09:30:23> LIBRARY: VectorCustomDialogs : Initialize - start; >> Error >> VectorCustomDialogs.dll not registered (please use asmreg.bat to register).  
2024-02-22 09:30:23> LIBRARY: VectorCustomDialogs : MessageDialog - start; >> Error >> VectorCustomDialogs is not initialized…”

Any Idea what might be causing this issue? Why is the .dll not registered?

Thanks!

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-02-22T14:53:38.786Z*

You’ll need to run the installer on each PC. Importing a method with a library will copy over the library files but will not register the dll.

---

## [Reply #3] kyledaly (@kyledaly)
*Posted: 2025-04-16T16:38:06.518Z*

Hi Eric, what would the file location be for the installer?

Hamilton developed a method for us using this library and I am trying to develop a method using the same library.

I went onto the computer where this method runs but I only found an uninstall file in the HAMILTON\Bin folder.

Thank you!

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-04-16T17:26:14.026Z*

When you run the installer found [here](https://download.hamiltonsupport.com/wl/?id=dRvBtM7Ko4e9GXsnBdU6u2PkAJsw2N3O), the pertinent files should be found in the following directory:

C:\Program Files (x86)\Hamilton\Library\VectorCustomDialogs

---

## [Reply #5] kyledaly (@kyledaly)
*Posted: 2025-04-16T23:04:41.145Z*

I found it. Thank you!

---
