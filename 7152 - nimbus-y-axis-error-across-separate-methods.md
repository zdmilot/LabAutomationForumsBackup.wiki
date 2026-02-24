# NIMBUS Y-Axis error across separate methods

- **Topic URL:** https://labautomation.io/t/nimbus-y-axis-error-across-separate-methods/7152
- **Topic ID:** 7152
- **Total Posts:** 1

---

## [Question #1] Ashwin Ojha (@asho)
*Posted: 2026-01-21T00:44:42.513Z*

Hi,

We’ve had a few runs stop due to an unexpected Y-axis error. Based off of the files shown below, could this be hardware related (motor dying)? I haven’t seen the crash happen live yet, but from the description, the instrument is just performing whatever it normally would… so if its in the middle of a run, the error can occur there, it can occur during an abort sequence once a method is stopped, or just normal operation. I tried to create a move test where I just told the 8 channels to move around the deck from labware to labware, over and over in a set of loops, but was not able to catch this issue.

Here’s the commlink file  

[![kernel event timeout](images/7152_001_568e339a5321163d2847d60487d75cba23d852a8.png)

kernel event timeout1347×660 21.3 KB](images/7152_001_568e339a5321163d2847d60487d75cba23d852a8.png "kernel event timeout")

Here’s the trace file  

[![image](images/7152_002_744fe56114d3a2be0611aeae6f73e38591b0d4d1.png)

image1895×306 24.3 KB](images/7152_002_744fe56114d3a2be0611aeae6f73e38591b0d4d1.png "image")

---
