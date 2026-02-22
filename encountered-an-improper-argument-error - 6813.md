# Encountered an improper argument Error

- **Topic URL:** https://labautomation.io/t/encountered-an-improper-argument-error/6813
- **Topic ID:** 6813
- **Total Posts:** 2

---

## [Question #1] Nat (@Nat)
*Posted: 2025-11-04T21:00:40.749Z*

Hi everyone,

I am back at it again with another instrument problem ![:melting_face:](https://labautomation.io/images/emoji/twitter/melting_face.png?v=14 ":melting_face:")

I tried running the weekly/daily maintenance protocol on our STAR Plus, but ran into an “encountered an improper argument” error when I opened either one of them. This error obviously doesn’t start the run, nor does it provide a trace file for me to troubleshoot with. I was wondering if anyone had any idea where this error is coming from. I tried restarting the computer and instrument to see if any backend processes were interfering with it, but no.

[![IMG_4870](images/6813_001_d116664d421b428157359068c0fce9c1ae386fad_2_690x397.jpeg)

IMG\_48701920×1107 86.8 KB](images/6813_001_d116664d421b428157359068c0fce9c1ae386fad_2_690x397.jpeg "IMG_4870")

---

## [Reply #2] Young Kim (@ykim988)
*Posted: 2025-11-13T23:51:09.696Z*

There isn’t too much information provided from your description but I would imagine it would have to do with a setting in the Hamilton System Configuration… perhaps wrong deck configuration. Did you do something to the PC prior to encountering the error? Reinstalling of Venus etc?

also make sure these files exist…  
C:\Program Files (x86)\HAMILTON\Methods\VM\StarLineDailyMaintenance.hsl and stp  
C:\Program Files (x86)\HAMILTON\Methods\VM\StarLineMaintenance\_StarPlus.lay and res  
These files come as part of Venus install so it should already be there.

Hope this helps,  
Young

---
