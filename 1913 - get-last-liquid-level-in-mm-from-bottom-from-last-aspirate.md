# Get last liquid level (in mm from bottom) from last aspirate

- **Topic URL:** https://labautomation.io/t/get-last-liquid-level-in-mm-from-bottom-from-last-aspirate/1913
- **Topic ID:** 1913
- **Total Posts:** 2

---

## [Question #1] Dominik Buchner (@dominik.b)
*Posted: 2023-07-29T17:08:35.020Z*

Hi there,

Is there a way to get the last liquid level measured in mm from bottom from the last aspirate? I’m trying to program an aliquoting smt and noticed that in Jet mode the first aliquot is always off, regardless of prerinsing or over-aspirate volume. So I figured that an easy fix for this might be to dispense a bit back into the source container. However to not hardcode that for every different container, I’d like to use the cLLD value from the aspirate just before. Any ideas on that?

best  
Dominik

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-07-31T13:52:41.286Z*

Hi Dominik - the following post should get you sorted out:

<https://forums.pylabrobot.org/t/capacitive-liquid-level-detection-lld-without-aspiration-dispense/1488/3?u=nickhealy_hamilton>

Immediately after the aspiration step (using cLLD) from the source container(s) you can retrieve the liquid level step data by calling the ‘1000uL Channel Get Last Liquid Level’ step.  
![image](images/1913_001_003941e5345616b3f7b03be9698ba8095e15a0d1.png)

The liquid height data returned from the step will still need to be parsed to be useful, which is done with a STAR Tools function made for this purpose. More detail can be found in the linked post.

STAR Tools also contains similar functions to support liquid height retrieval using MPH as well.

-Nick

---
