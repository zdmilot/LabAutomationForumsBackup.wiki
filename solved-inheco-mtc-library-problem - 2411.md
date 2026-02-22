# [Solved] Inheco MTC Library Problem

- **Topic URL:** https://labautomation.io/t/solved-inheco-mtc-library-problem/2411
- **Topic ID:** 2411
- **Total Posts:** 6

---

## [Question #1] Nat (@Nat)
*Posted: 2023-11-09T16:51:06.038Z*

Hi everyone,

I hope someone could help me out here since I am lost. I have 4 Inheco CPAC that is connected to my instrument but I’m experiencing difficulties using the Inheco MTC library provided from by driver. Every time I tried to run the protocol using the library to control the CPAC via Venus, this error pops up.

![Screen Shot 2023-10-25 at 4.40.50 PM](images/2411_001_0dd703ee80d40209bed3f71e15910afe24448dfc.png)

I tried reaching out to my local Hamilton team but I’m also experiencing difficulties reaching out to them.

Any help is appreciated as always,

-Nat

---

## [Reply #2] hoai nguyen (@chips-a-hoai)
*Posted: 2023-11-09T17:35:19.114Z*

It might be improper installation of the library drivers. I believe this is a .exe installation file that is required because you are using Inheco’s controller.

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-11-09T17:39:37.358Z*

Hi Nat,

It looks like the driver installer may need to be run (or repaired). If you could upload your test method and a trace file to [this folder](https://download.hamiltonsupport.com/wl/?id=ztUaBHqQBnYresCYx5l1CG5rosE3ToFQ) that could potentially help us diagnose further. Password is Hamilton23.

I can also help get you in touch with your local team who may be more familiar with your setup. I messaged you separately.

Thanks,

-Eric

---

## [Reply #4] Nat (@Nat)
*Posted: 2023-11-09T17:55:53.650Z*

Hi [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)

I am unsure on what you mean by a trace file nor have a clear idea of what that is. Could you further elaborate please?

Thank you  
Nathalia

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-11-09T18:51:58.397Z*

Every time you execute a method using run control, it creates a \*.trc file, which is the trace or Log File. These are kept in the Hamilton\LogFiles directory. The name of the file will be the method’s name, followed by a unique run id. You can sort the folder by Date Modified to help find the trace file that had the error.

---

## [Reply #6] Nat (@Nat)
*Posted: 2023-11-10T17:25:28.775Z*

UPDATE: The issue has been resolved thanks to [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) ![:partying_face:](https://labautomation.io/images/emoji/twitter/partying_face.png?v=12 ":partying_face:")

---
