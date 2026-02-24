# Library to change container / rack definitions

- **Topic URL:** https://labautomation.io/t/library-to-change-container-rack-definitions/2541
- **Topic ID:** 2541
- **Total Posts:** 5

---

## [Question #1] Bradley Bare (@BirdBare)
*Posted: 2023-12-04T21:06:18.715Z*

Hello,

I’d like to change the side touch height dynamically in my method. Is there a library to do that?

Thanks,  
Bradley

---

## [Reply #2] Huajiang Wei (@Huajiang)
*Posted: 2023-12-04T23:45:31.173Z*

To do this, you have to use the COM object of HxLabwr2.Container and HXCFGFILLib.HxCfgFile in hsl. But change of files may not affect deck layout, you may have to reload the rack.

---

## [Reply #3] Bradley Bare (@BirdBare)
*Posted: 2023-12-06T01:52:37.404Z*

Thank you! I will play with it.

---

## [Reply #4] Huajiang Wei (@Huajiang)
*Posted: 2023-12-06T02:13:28.697Z*

you can put following hsl code in your method/hsl to change the touch side height of container file.

```
   object cfg;
   cfg.CreateObject("HXCFGFILLib.HxCfgFile");
   cfg.LoadFile("C:\\Program Files (x86)\\HAMILTON\\LabWare\\Test\\Cup.ctr");
   cfg.PutDoubleValueInDataDef("CONTAINER",3,"default","TchHt",25); //25 for touch side height
   //cfg.SerializeFile("C:\\Program Files (x86)\\HAMILTON\\LabWare\\Test\\Cup.ctr",1); //to binary file
   cfg.StoreFile("C:\\Program Files (x86)\\HAMILTON\\LabWare\\Test\\Cup.ctr",1); //to text file
   cfg.ReleaseObject();
```

---

## [Reply #5] Bradley Bare (@BirdBare)
*Posted: 2023-12-07T23:42:13.037Z*

This worked. You are a genius!

---
