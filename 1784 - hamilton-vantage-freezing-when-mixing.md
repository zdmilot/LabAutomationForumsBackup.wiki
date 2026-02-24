# Hamilton Vantage freezing when mixing

- **Topic URL:** https://labautomation.io/t/hamilton-vantage-freezing-when-mixing/1784
- **Topic ID:** 1784
- **Total Posts:** 5

---

## [Question #1] Ediagnostics (@Ediagnostics)
*Posted: 2023-07-03T14:18:10.865Z*

Hello,

I have a question regarding mixing with the Hamilton Vantage. I have noticed that sometimes when I perform high repetition mixing steps with high volume (20-30 mixing cycles with 750µl each repetition using 1000µl tips with the 1000µl channels) that the system freezes/becomes very slow occasionally.  
I assume this has something to do with the position of the piston, but I’m not sure.

This started happening recently because I have been working on new methods where 30-60ml of reagents need to mixed.  
Can anybody tell me what is going on exactly and the best way is to avoid this freezing/slowing down?

Kind regards,  
Ed

---

## [Reply #2] hoai nguyen (@chips-a-hoai)
*Posted: 2023-07-03T14:43:38.710Z*

There is a timeout timer. I forgot the exact number, but between 3-5 mins. I would break up your mixing into 2 or 3 steps of 10/15 cycles each depending on your mixing speed.

---

## [Reply #3] Evan (@evwolfson)
*Posted: 2023-07-03T14:57:18.155Z*

One time I set a 10 cycle, 1mL volume tipmixing step with 0.1uL/s pipetting speed. It looked like the system froze up without error and I had to end process to get out of the loop.

Theoretically, that tipmix would have taken over 5 hours - luckily I didn’t have to wait that long. Worth double checking your variables before looking into advanced issues.

---

## [Reply #4] Ediagnostics (@Ediagnostics)
*Posted: 2023-07-04T09:06:28.116Z*

Hey I think this is what’s going on, thanks. I will try and split up the mixing steps into two cycles.

[@evwolfson](/u/evwolfson) I will check the variables but I’m quite sure it’s what chips-a-hoai mentioned, thanks for the input.

---

## [Reply #5] Evan (@evwolfson)
*Posted: 2023-07-05T12:59:46.157Z*

I’m glad it’s not the variables issue - very humbling when the problem is your own damn fault ![:sweat_smile:](https://labautomation.io/images/emoji/twitter/sweat_smile.png?v=12 ":sweat_smile:")

---
