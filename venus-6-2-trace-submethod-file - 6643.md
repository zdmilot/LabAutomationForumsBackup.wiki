# Venus 6.2 - trace submethod file

- **Topic URL:** https://labautomation.io/t/venus-6-2-trace-submethod-file/6643
- **Topic ID:** 6643
- **Total Posts:** 2

---

## [Question #1] Thomas Lessinger (@Dr_TL)
*Posted: 2025-09-28T08:25:22.025Z*

Hi. I am trying to create a trace to actually trace to the free standing Submethod file name. I cannot find a function within the libraries that allow me to do this. All I find is a way to trace the main file in use. Can someone tell me how to do it (in Venus or HSL)?

---

## [Reply #2] Pascal Houtzager (@Pascal)
*Posted: 2025-09-29T08:31:21.873Z*

Hello [@Dr\_TL](/u/dr_tl)

Please see below snippet

```
TRACELEVEL::TraceAction(TRACE_LEVEL_RELEASE,TRACELEVEL::ACTION::START,GetFunctionName(),GetFileName(),"");
```

That should do the trick. You have to have he ASW.Global library installed and TraceLevel

Otherwise you can use the GetFileName and GetFunctionName and GetMethodName as your buildingblocks!

Happy to help!

---
