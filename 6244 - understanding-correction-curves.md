# Understanding Correction Curves

- **Topic URL:** https://labautomation.io/t/understanding-correction-curves/6244
- **Topic ID:** 6244
- **Total Posts:** 2

---

## [Question #1] Martin (@Martin)
*Posted: 2025-06-27T06:11:31.943Z*

Hello everyone,  
I recently realized that I apparently misunderstood a detail about the correction curve for years and have now found out by chance that it must be different. It would be great if you could tell me more about this.

It’s a detail that only comes into play in Multi-DIspense mode.

Assuming the correction curve looks something like this:  
volume - corrected volume  
0 - 0  
100 - 101  
500 - 600  
1000 - 1200

And in the pipetting step, we would want to aspirate 1000 µl, then dispense 100 µl several times.  
As I understood it so far, 1200 µl would then be aspirated (the entry at 1000 µl counts) and then 101 µl would be dispensed several times (the entry at 100 µl counts).

After my last tests, however, I believe that it must be different. Could it be that the position of the plunger is relevant, so in the example it would be calculated at the first dispense in the table? Entry at 1000 µl (=1200 µl) minus extrapolated entry at 900 µl (=880 µl) resulting in 120 µl being dispensed? After the plunger position is below 500 µl, the extrapolated values between 100 and 500 µl count, resulting in ~125 µl being dispensed per step?

Many thanks in advance for your clarification

---

## [Reply #2] Roooo (@Roooo)
*Posted: 2025-06-27T06:39:17.726Z*

There is information in the eBook\_Liquid Handling Reference Guide on multidispensing correction curves which is in the Hamilton Guides section of this [page](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2). You are right that adjusting the 100 uL correction point is not how you would control the amount dispensed in your example.

---
