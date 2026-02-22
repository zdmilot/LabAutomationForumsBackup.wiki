# ODTC tracing

- **Topic URL:** https://labautomation.io/t/odtc-tracing/4470
- **Topic ID:** 4470
- **Total Posts:** 2

---

## [Question #1] Brad  M. (@Brad)
*Posted: 2024-09-02T21:38:46.448Z*

Hi All,

I feel like this has been asked before but I searched and can’t find the thread so…

Does anybody know how to minimize the number of ODTC TempEvents that get traced into the Hamilton trace file? If you have an ODTC, you know that its temp traces occupy 99% of your trace file space and make the files hard to read.

We have two ODTCs per system and the traces are… unwieldy. Certainly we can write a script to clean the trace files after the fact but looking for other suggestions.

Anybody found a workaround for the ODTC traces?

Thanks!

---

## [Reply #2] Pascal Houtzager (@Pascal)
*Posted: 2024-09-03T07:35:55.385Z*

Yes there is one ![:slightly_smiling_face:](https://labautomation.io/images/emoji/twitter/slightly_smiling_face.png?v=12 ":slightly_smiling_face:")

And it’s simple, for my own written controller I included it an an option because for some methods I just want to see them, for others I don’t care.

[![image](images/4470_001_ecdb07a35a67ef0faf01a05e9a755ac25904cb7f.png)

image785×158 13.7 KB](images/4470_001_ecdb07a35a67ef0faf01a05e9a755ac25904cb7f.png "image")

---
