# Loop ends abruptly

- **Topic URL:** https://labautomation.io/t/loop-ends-abruptly/4494
- **Topic ID:** 4494
- **Total Posts:** 3

---

## [Question #1] Nikolay (@Nikolay)
*Posted: 2024-09-05T11:13:30.262Z*

Hello. I’m trying to fill 32 tubes by doing the following:

1. aspirate 160 uL
2. dispence 16 x 10uL iterating through the sequence of the tubes
3. repeat 1+2 once

If I programm this as 16x loop inside 2x loop (see screens) , then it’s executed only once filling only 16 tubes. There is no error message.

I can only fill all 32 tubes if I copy+paste the same code twice. This works but … feel lame? I’d like to understand what I’m doing wrong with the loop-inside-anotehr loop approach, if anyone could help ?  

[![image](images/4494_001_06e682779fada540784a03cb4dc53fea8b6201ea.png)

image1073×541 40.1 KB](images/4494_001_06e682779fada540784a03cb4dc53fea8b6201ea.png "image")

  

[![image](images/4494_002_a90c1037a9735f1e760f9157a9da3a7ddae78039.png)

image838×709 13.5 KB](images/4494_002_a90c1037a9735f1e760f9157a9da3a7ddae78039.png "image")

  

[![image](images/4494_003_f8a4d10935bbb113ff501f11dfddb27528adae90.png)

image1092×620 53 KB](images/4494_003_f8a4d10935bbb113ff501f11dfddb27528adae90.png "image")

  

[![image](images/4494_004_64304616999cb51cc646aedd033a703ead34ef8c.png)

image846×1154 18.9 KB](images/4494_004_64304616999cb51cc646aedd033a703ead34ef8c.png "image")

---

## [Reply #2] Sorro (@Sorro)
*Posted: 2024-09-05T12:03:46.570Z*

Hi Nikolay,  
this is just a wild guess, but maybe the loop counter variables, that are named the same, might be the root of your problem.  
HTH,  
Sorro

---

## [Reply #3] Nikolay (@Nikolay)
*Posted: 2024-09-05T12:09:34.081Z*

thank you [@Sorro](/u/sorro) - indeed this seems to be the rootcause. After updating variable name to loopCounter2 in the second look it works as expected. I didn’t realize the implication of this variable - thought the number of cycles explicitly determines the number of repeats, but it all makes sense now

---
