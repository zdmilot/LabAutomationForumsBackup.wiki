# Extrapolate # of Samples Processed From Channel Pattern

- **Topic URL:** https://labautomation.io/t/extrapolate-of-samples-processed-from-channel-pattern/6436
- **Topic ID:** 6436
- **Total Posts:** 4

---

## [Question #1] VantageHandler (@VantageHandler)
*Posted: 2025-08-14T19:46:14.660Z*

Is there a way to count samples processed in a pipetting loop based on the channel pattern used on each iteration of the loop?

For example, if the first iteration through the loop uses “11110000” as a channel pattern, I’d like to add the integer 4 to my Samples Processed variable (and or subtract from my Samples Left To Process variable), whereas if the second iteration uses “11000000”, I’d like it to follow suite and use a value of 2.

Any libraries for this function?

---

## [Reply #2] Ben (@bp11)
*Posted: 2025-08-15T04:33:55.171Z*

I don’t know of an easy native function off the top of my head, but I would create a submethod with the channel pattern as an input variable. Loop through the channel pattern (i=8 iterations in your case) and use the string library function StrMid to return the channel pattern character at the position of interest (your loop counter variable). P.S. don’t forget to iterate your *first*emphasized text\*\* argument in the StrMid function as well. Convert the returned string character into an integer using StrIVal and add to your total (Samples Processed variable). Subtract from your Samples Left To Process Variable or end your pipetting loop once your Samples Processed value is equal to your known Number of Samples to process ![:slightly_smiling_face:](https://labautomation.io/images/emoji/twitter/slightly_smiling_face.png?v=14 ":slightly_smiling_face:")

Another way is to use the StrFind function and search for the substring “0”. Based on your return value, you can extrapolate how many channels were used before you run into a “0”. Note: this has more assumptions than the solution above and may not fit your use case depending on how your channel pattern is configured

---

## [Reply #3] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-08-19T19:36:56.428Z*

Hi [@VantageHandler](/u/vantagehandler) ,

To do this, I find using the **strReplace** function within the HSLStrLib is the easiest function to use to get the information you requested. If you replace the string value “1” with “1”, nothing will change on your channel pattern, but the return value is the count of the number of times the replacement took place. Which in your case is the number of active channels.

[![image](images/6436_001_30f91778bea24e7fee58c82fc4c2d42c3e6b7bc5.png)

image857×398 10.8 KB](images/6436_001_30f91778bea24e7fee58c82fc4c2d42c3e6b7bc5.png "image")

[![image](images/6436_002_8f8bae7967998784c2912786fc1848d4a8b1b658.png)

image688×293 6.03 KB](images/6436_002_8f8bae7967998784c2912786fc1848d4a8b1b658.png "image")

---

## [Reply #4] VantageHandler (@VantageHandler)
*Posted: 2025-08-20T15:24:38.011Z*

Thank you both [@BrandonBare\_Hamilton](/u/brandonbare_hamilton), [@bp11](/u/bp11)!

StrFind searching for the first “0” in my channel pattern (if present) was quick and easy to implement and worked exactly as intended.

StrReplace is even cleaner for this purpose - so thank you both for opening my eyes to some new-to-me-functions within the HSLStrLib!

---
