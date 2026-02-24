# 5mL Channel Move to Position Command for Channel 4 vs Channel 1

- **Topic URL:** https://labautomation.io/t/5ml-channel-move-to-position-command-for-channel-4-vs-channel-1/1462
- **Topic ID:** 1462
- **Total Posts:** 3

---

## [Question #1] Landon Sturgeon (@sturgeoj)
*Posted: 2023-05-03T18:15:40.039Z*

Hi All!

I’ve been using the `5mL Channel Move to Position` command to place Channel 1 to a specific sequence location. I was wondering if there was a way to do this with Channel 4 rather than Channel 1? I don’t see any way to do this from the UI but let me know if I’m missing something!

If this has been answered before please let me know and I can take this comment down to prevent comment bloat.

Thanks!

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-05-03T18:37:46.814Z*

[@sturgeoj](/u/sturgeoj) - The type of custom channel movement you are describing is supported in the STAR tools suite, which is linked in Eric’s [materials download](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries&mode=grid).

[![image](images/1462_001_a557d9260ed92c8433b8f2355f696ad186a55d97_2_690x277.png)

image1395×562 69.8 KB](images/1462_001_a557d9260ed92c8433b8f2355f696ad186a55d97_2_690x277.png "image")

For the channel pattern, use a value or a variable that maintains a value of “0001” (or whatever desired channel - this is assuming you have four 5mL channels).

For the end Z height, **I strongly recommend using safe traverse height (245.0mm).**

-Nick

---

## [Reply #3] Landon Sturgeon (@sturgeoj)
*Posted: 2023-05-03T18:42:04.560Z*

This looks great! Thank you so much Nick. Testing it now so I might have some questions in the future but thanks again.

---
