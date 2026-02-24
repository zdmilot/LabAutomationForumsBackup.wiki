# MPE error

- **Topic URL:** https://labautomation.io/t/mpe-error/1470
- **Topic ID:** 1470
- **Total Posts:** 3

---

## [Question #1] awaller (@awaller)
*Posted: 2023-05-04T20:09:10.504Z*

Hi there,

I was half way through a method that used the MPE2 positive pressure manifold.  
I have run 6 rounds of filtration that all worked fine.  
Now I am getting a strange error.

I have removed the filter plate, it re-initializes properly without error, but when I resume the method, I get the same error again.

Any help interpreting this error message would be great.

Thanks,

[![image](images/1470_001_1323db3862b59c180ab71610543579192351aea9_2_690x101.png)

image1350×198 12.3 KB](images/1470_001_1323db3862b59c180ab71610543579192351aea9_2_690x101.png "image")

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-05-04T20:56:40.988Z*

[@awaller](/u/awaller) - Troubleshooting errors without context of the command that failed along with a trace file is difficult. Usually the error message alone is not sufficient to identify the issue.

Can you please provide a trace from the run that errored?

-Nick

---

## [Reply #3] awaller (@awaller)
*Posted: 2023-05-04T21:10:43.544Z*

Hi Nick,

I found the error in the trace file.  
I had mistakenly changed one of the MPE times to 0.

Thanks

---
