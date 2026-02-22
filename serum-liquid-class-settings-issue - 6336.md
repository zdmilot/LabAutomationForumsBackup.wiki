# Serum Liquid Class Settings issue

- **Topic URL:** https://labautomation.io/t/serum-liquid-class-settings-issue/6336
- **Topic ID:** 6336
- **Total Posts:** 3

---

## [Question #1] ewanfyffe (@ewanfyffe)
*Posted: 2025-07-24T08:59:16.673Z*

Hi,

I am currently trying to make a liquid class using the LVK with the aim of aspirating and dispensing Serum multiple times using the same set of tips.  
Currently i have to use a new tip for each transfer of matrix, and that quickly becomes a lot of tips, when it seems like 8 would do.  
I am using 300 µL tips and transferring between 70 and 120 µL of matrix.  
Does anyone have any liquid class settings or advice for this kind of task?

These are the setting i have been trying, along with a 3 x 300µL pre rinse, with not much luck. The amount of variation I am getting can be seen in the second image.

[![image](images/6336_001_19f2ad594c6fc78a69e07e0e9525b54d99a77f59.png)

image275×266 3.41 KB](images/6336_001_19f2ad594c6fc78a69e07e0e9525b54d99a77f59.png "image")

[![image](images/6336_002_cabbe07584d57a7624bae6a373645d360a8a8d1a_2_345x204.jpeg)

image763×453 63.4 KB](images/6336_002_cabbe07584d57a7624bae6a373645d360a8a8d1a_2_345x204.jpeg "image")

Thanks,  
Ewan

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-07-24T12:49:41.904Z*

Hi [@ewanfyffe](/u/ewanfyffe) ,

Based on your parameters, I’m guessing this is a Jet Empty dispense. I have found that I get more consistent results for repeated aspiration/dispense when using a slower Surface Empty dispense and using the surrounding liquid to wick the droplets off the tip. Even if it is an empty well, you can dispense at 2 mm from the bottom with no liquid following to mimic this behavior as the volume that is being dispensed will surround the tip.

I would recommend trying a something like the following:

[![image](images/6336_001_2f8c875cf94f97393b9425df2da6160abc095beb.png)

image453×494 47.2 KB](images/6336_001_2f8c875cf94f97393b9425df2da6160abc095beb.png "image")

---

## [Reply #3] ewanfyffe (@ewanfyffe)
*Posted: 2025-07-24T13:51:58.474Z*

Hi Brandon,

You are correct, i have been using a jet empty. I got 100 uL working pretty well, then tried, and gave up, on getting 40 to work. Thank you for the suggestion, i will go and try those settings now.

Ewan

---
