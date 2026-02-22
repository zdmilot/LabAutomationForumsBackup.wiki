# TADM curve interpretation

- **Topic URL:** https://labautomation.io/t/tadm-curve-interpretation/1495
- **Topic ID:** 1495
- **Total Posts:** 10

---

## [Question #1] Martin (@Martin)
*Posted: 2023-05-11T05:48:08.288Z*

Hello everyone,

in one of my pipetting steps, I observe suspicious TADM curves in about 5 % of all dispense steps:

[![image](images/1495_001_0f9c7651e72613db2d24f17742702797d7816752_2_486x500.jpeg)

image642×660 69.8 KB](images/1495_001_0f9c7651e72613db2d24f17742702797d7816752_2_486x500.jpeg "image")

I would interprete that the actual dispense of liquid is completed after ~420 ms, after the curve dropped down to ~600 Pa. But what happens after that? In most pipetting steps, the pressure stays at ~600 Pa, but some ‘start jumping’ or even the pressure drop stops at ~1000 Pa. Some curves finish with > 300 Pa causing an TADM error.

The used dispense type is jet part volume; 100 µl are aspirated and 100 µl are dispensed (no pre and post aliqots)

The method with the mentioned pipetting step runs on several machines, each showing the same effect. Therefore, we don’t think it is a hardware issue.

Do you know this phenomenon? Do the pipetting results of transfers with suspicious TADM curve differ from all other pipetting results? What might be the liquid class (or pipetting) property to reduce or stop it?

Thanks in advance  
Martin

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-05-11T13:30:51.405Z*

[@Martin](/u/martin) - You can find guidance on interpretation of TADM curves in the TADM programmer’s manual as well as the Liquid handling guide in the [Hamilton materials share.](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Guides&mode=grid)

The phenomena you have pointed out at the end of some dispense curves is called fraying, and is generally normal and not cause for concern. If you are using the guard bands for runtime dispense, monitoring, I would recommend raising the final point of the upper band so these don’t trigger errors.

[![image](images/1495_001_4912f810b0e633754bf4ef55a3fb6ae6fd5c19e4_2_448x375.png)

image853×713 108 KB](images/1495_001_4912f810b0e633754bf4ef55a3fb6ae6fd5c19e4_2_448x375.png "image")

The curves that fray at the end don’t necessarily indicate a quantitative deviation in dispense volume, but it is difficult to be certain without running a gravimetric or photometric protocol to measure volumes.

Given that these are consecutive jet part dispenses, I would check the curve data to see if the transfers with the frayed ends happen to be the last aliquot in the cycle. This may indicate that a minute amount of air is being introduced at the very end of the last dispense after plunger movement stops. This could be completely inconsequential.

If this does indicate a shortage of final aliquot volume, then this could be addressed with a correction curve point adjustment in the liquid class, prewetting the tip upon first aspiration (if not already), or adding a prealiquot volume.

Again, this curve behavior does not mean the transfer is not working as intended. I am just trying to provide the best insight I can without being in front of the system. If your assay is running robustly, this is likely little cause for concern.

-Nick

---

## [Reply #3] max (@max)
*Posted: 2023-05-12T06:38:32.393Z*

Hi [@NickHealy\_Hamilton](/u/nickhealy_hamilton) and [@Martin](/u/martin),  
thanks for these fascinating insights! What I would also be interested in, because I have observed it several times: why do a few of the curves remain at a constantly high pressure level after fraying at the end while others remain on a lower pressure level?

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-05-12T15:14:05.724Z*

[@max](/u/max) - I am actually not 100% sure. I will need to inquire internally so see if I can get more information and insight. I will let you know if I hear anything useful.

-Nick

---

## [Reply #5] Kate (@TechsupportCLS)
*Posted: 2024-04-26T21:41:53.968Z*

I’m just starting to learn about using TADM to monitor methods. I have a method that is not being particularly accurate so I enabled monitoring on 2 different Hamilton to compare results. Why are they so dramatically different? The step is aspirating 10uls with 10ul tips.  

[![image](images/1495_001_36daf571510fa858cb48e5359231d51b96edd339_2_371x500.jpeg)

image560×753 86.8 KB](images/1495_001_36daf571510fa858cb48e5359231d51b96edd339_2_371x500.jpeg "image")

  
The dispense step is also pretty different:  

[![image](images/1495_002_772e8ce164e79464507e075117ac46cdcd369218_2_385x500.jpeg)

image538×697 84.1 KB](images/1495_002_772e8ce164e79464507e075117ac46cdcd369218_2_385x500.jpeg "image")

  
Is this variation expected between instruments?

---

## [Reply #6] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-04-29T13:33:38.179Z*

Hi [@TechsupportCLS](/u/techsupportcls) ,

Can you confirm both pipetting steps are using identical liquid classes, liquids and parameters? Any variance will change the overall results of the TADM curves. Are the tips also fresh for both examples? It looks like some of the tips are either used already or have had a pre-wet step. The ones marked appear to be from fresh tips or what I would expect from fresh tips. Wetted tips will always look slightly different from dry tips on the TADM graph.

[![image](images/1495_001_dc4e2f02d8ced6494b3efc30a063b53f2b458a2b_2_369x500.jpeg)

image558×755 91.2 KB](images/1495_001_dc4e2f02d8ced6494b3efc30a063b53f2b458a2b_2_369x500.jpeg "image")

---

## [Reply #7] Martin (@Martin)
*Posted: 2024-04-29T14:07:44.408Z*

we also observed that under certain circumstances the tip lot can be the source of such a difference if filter tips were used.

---

## [Reply #8] Kate (@TechsupportCLS)
*Posted: 2024-04-29T15:29:23.398Z*

Hi,

Yes the steps have identical liquid classes, liquids and parameters as well as fresh tips. The tips are unfiltered and straight out of the box.

One key difference I forgot to mention in my initial post is that the first graphs are from a CO-RE II hamilton and the second graphs are from a CO-RE I. The tips in both cases are CO-RE II

---

## [Reply #9] Kate (@TechsupportCLS)
*Posted: 2024-04-29T15:32:05.277Z*

That’s interesting to hear. We have a new lot of unfiltered tips and the inaccuracies I’m seeing started with the new lot. Unfortunately I don’t currently have another lot to compare with. ![:frowning:](https://labautomation.io/images/emoji/twitter/frowning.png?v=12 ":frowning:")

---

## [Reply #10] Martin (@Martin)
*Posted: 2024-05-01T13:12:30.307Z*

but if you use unfiltered tips, it must be a different reason because in our case, the differences in TADM curves were caused by the filter material of different lots.

---
