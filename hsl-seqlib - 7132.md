# HSL SeqLib

- **Topic URL:** https://labautomation.io/t/hsl-seqlib/7132
- **Topic ID:** 7132
- **Total Posts:** 5

---

## [Question #1] angryduckyduck (@angryduckyduck)
*Posted: 2026-01-15T18:37:27.139Z*

Can someone please explain how to use functions in HSL SeqLib to take a sequence of a full plate & then select specific wells/columns from it to pipette into/out of? Thanks!

This is also a good space to share other aspects of HSL SeqLib that you may need help with or to show off any helpful methods you have!

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2026-01-15T20:37:26.598Z*

Hi [@angryduckyduck](/u/angryduckyduck) ,

Can you elaborate on what you are trying to do? Like for example, are you trying to show a dialog to allow the user to select wells? Or are you trying to find what well is in the nth sequence position?

The HSLSeqLib is very basic in its functionality, but it performs the base line functions to build/edit sequences.

---

## [Reply #3] angryduckyduck (@angryduckyduck)
*Posted: 2026-01-15T21:29:37.863Z*

Hi Brandon,

I have a 24 well plate, which has a sequence assigned to it that includes all the wells. How do I, within the script, select 1 specific column to go to without making a new sequence for each column?

I have a lot of experience with Tecan Fluent control, and to do a similar thing using that I would always have the 1st column selected, then set a well offset such that it will go to the column I want.

This is something that will be hard-coded into the method since certain wells will contain different elements of the assay and that plate layout will not change.

Thanks!

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2026-01-15T23:15:19.584Z*

Hi [@angryduckyduck](/u/angryduckyduck) ,

You actually can accomplish that with the HSLDevLib and the DevEditSequences functions. If you set the timeout time to 0, it won’t show the dialog for the sequence editing tool but will still edit the sequence based on the start and stop points that you calculate. See below for an example:

**Logic:**  

[![image](images/7132_001_b148094e52c82a0bca0c11abe299b3470e936cf5.png)

image469×285 18.5 KB](images/7132_001_b148094e52c82a0bca0c11abe299b3470e936cf5.png "image")

**Submethod parameters:**  

[![image](images/7132_002_cf6f4cc876bf641f0ee22996332463ac2cb52786.png)

image976×714 15.2 KB](images/7132_002_cf6f4cc876bf641f0ee22996332463ac2cb52786.png "image")

**Calling submethod:**  

[![image](images/7132_003_43408a218cce15ac73f958d44bd5592425f44e8c.png)

image544×142 10.1 KB](images/7132_003_43408a218cce15ac73f958d44bd5592425f44e8c.png "image")

[![image](images/7132_004_f6a2b420ba9277307d50be97e9336d5e24637c9d.png)

image639×594 11.5 KB](images/7132_004_f6a2b420ba9277307d50be97e9336d5e24637c9d.png "image")

Now if you have VENUS 6, you can also do this in a PowerStep:  

[![image](images/7132_005_80516bf97ad1377855f1de19a42e41d11cf3d294_2_690x471.png)

image1360×929 116 KB](images/7132_005_80516bf97ad1377855f1de19a42e41d11cf3d294_2_690x471.png "image")

---

## [Reply #5] Patrick (@PatrickM)
*Posted: 2026-01-16T07:50:29.953Z*

If you always want to jump to the same well and it’s hard-coded, you can just use “Set Current Position” from the basic command sin the toolbox, no library needed. If you want to start working with loops you can use the Increment step from SeqLib, which allows you to move the current position along a sequence more dynamically.

---
