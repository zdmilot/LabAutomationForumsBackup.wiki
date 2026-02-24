# Preferred/best library for user prompts?

- **Topic URL:** https://labautomation.io/t/preferred-best-library-for-user-prompts/4482
- **Topic ID:** 4482
- **Total Posts:** 6

---

## [Question #1] NFred (@NFred)
*Posted: 2024-09-04T08:34:45.469Z*

I need to have prompts for loading labware, filling reservoirs etc. Custom Dialogs feel a bit clumsy and I am wondering what would be best library to include prompts for the user? I downloaded the Deck Loading Instructions-library, but that one doesn’t seem to come with any kind of documentation…

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-09-04T14:13:47.169Z*

I would recommend checking out the [ASW Vector Custom Dialogs library](https://download.hamiltonsupport.com/wl/?id=dRvBtM7Ko4e9GXsnBdU6u2PkAJsw2N3O) that’s uploaded to the Hamilton Libraries file share. This library provides a vast amount of functions for dialog input/outputs (for lists, checkboxes, loading dialogs, etc) and runtime status messages. This library was developed by our internal **A**pplication **S**oft**W**are team and is incorporated into many of Hamilton’s standard solutions and frameworks.

![image](images/4482_001_0133992f4834c06d053cc8a9ecb15153cccee174.png)

The latest version is compatible with VENUS 6 (older standard dialogs and the ASW GUI have been deprecated). Be sure to install the [ASW Standard library](https://download.hamiltonsupport.com/wl/?id=TEZuruiAhGaIIyrx8CA2O9VTxvFCaDvK) first.

The learning curve is steeper than the default Custom Dialogs and editor in VENUS, but it allows for more consistent formatting and control. It includes an html help file that breaks down each function.

I hope this helps!

---

## [Reply #3] NFred (@NFred)
*Posted: 2024-09-05T05:16:44.144Z*

Thanks so much [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) ,this looks perfect ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #4] NFred (@NFred)
*Posted: 2024-09-06T06:16:08.171Z*

A follow-up question: I am trying to copy the VectorCustomDialogs´ LoadingDialog- demo method, and just replace the default path for the pictures with my own, but I just can’t seem to get it work.  

[![Screenshot 2024-09-06 091221](images/4482_001_bd8e8225838b866fda35a2e26f3a1f252809eaa5_2_690x420.png)

Screenshot 2024-09-06 0912211256×765 65.3 KB](images/4482_001_bd8e8225838b866fda35a2e26f3a1f252809eaa5_2_690x420.png "Screenshot 2024-09-06 091221")

  

[![Screenshot 2024-09-06 091136](images/4482_002_9bcae9e4340e9d9df9fdeaa182d7c68dc88c106f_2_690x250.png)

Screenshot 2024-09-06 0911361348×490 17 KB](images/4482_002_9bcae9e4340e9d9df9fdeaa182d7c68dc88c106f_2_690x250.png "Screenshot 2024-09-06 091136")

Is there some condition for the location of the pictures? I just get these white boxes with the red crosses…  

[![Screenshot 2024-09-06 091648](images/4482_003_94aa420dbd231c1cf37aa26e48153c370f98332a_2_605x500.png)

Screenshot 2024-09-06 0916481203×993 57.2 KB](images/4482_003_94aa420dbd231c1cf37aa26e48153c370f98332a_2_605x500.png "Screenshot 2024-09-06 091648")

---

## [Reply #5] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-09-06T13:14:16.865Z*

Hi [@NFred](/u/nfred) ,

I would suggest tracing out your image paths that you created to make sure it matches where the files are located. I suspect your issue is related to that.

Note that the FilGetMethodsPath will return the folder **C:\Program Files (x86)\HAMILTON\Methods**

---

## [Reply #6] NFred (@NFred)
*Posted: 2024-09-09T05:48:18.017Z*

Thanks, finally got it working. The path needs to be defined only forward from “C:\Program Files (x86)\HAMILTON\Methods”, apparently.

---
