# CSV File open with browse prompt: SQL WHERE Clause Synthax error

- **Topic URL:** https://labautomation.io/t/csv-file-open-with-browse-prompt-sql-where-clause-synthax-error/7058
- **Topic ID:** 7058
- **Total Posts:** 5

---

## [Question #1] KevinJ (@KevinJ)
*Posted: 2026-01-04T03:29:44.056Z*

Hello,  
I designed a simple method where a user can browse, upload its CSV that contains 3 columns (Source plate, well, confluency)

I want to put Use a SQL Query to Enhance File Read:  

[![image](images/7058_001_5952213457900be9d7bf2782e27e89ad5a9e593f_2_410x500.png)

image698×850 39.4 KB](images/7058_001_5952213457900be9d7bf2782e27e89ad5a9e593f_2_410x500.png "image")

I believe the variable is being treated as a string. I tried a few different synthax but no luck so far.  
(I am following this tuto and doing it my way ![:wink:](https://labautomation.io/images/emoji/twitter/wink.png?v=14 ":wink:")  
<https://raverobot.com/how-to-write-a-hitpick-method-in-hamilton-venus/>

Is it possible to do it this way (i.e. link the file to a variable and put it in the Command String section)?

Thank you!

---

## [Reply #2] Robin Yin (@Robin)
*Posted: 2026-01-04T05:44:39.874Z*

you can check this demo [CSV\_Query\_Example\_21Oct2022.pkg :: Hamilton](https://download.hamiltonsupport.com/wl/?id=SVjS8Q0PHbuIEbWUEek4HYdIyZWDVFdi),  
[VENUS SQL Help - Hamilton (Venus) - Lab Automation Forums](https://labautomation.io/t/venus-sql-help/625/7)

---

## [Reply #3] Patrick (@PatrickM)
*Posted: 2026-01-04T14:11:01.149Z*

Apart from Robin’s example, you should use a variable to create your SQL string. The HslStr library is your friend here for inserting a variable into a string. Also, your 20 is a value and should be in si gle quotes, eg ‘20’.

---

## [Reply #4] KevinJ (@KevinJ)
*Posted: 2026-01-05T01:16:11.878Z*

Amazing, thank you very much!

---

## [Reply #5] KevinJ (@KevinJ)
*Posted: 2026-01-05T01:16:38.399Z*

Understood, thank you for the advice!

---
