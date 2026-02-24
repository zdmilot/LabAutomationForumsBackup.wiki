# How to I return an array size?

- **Topic URL:** https://labautomation.io/t/how-to-i-return-an-array-size/4575
- **Topic ID:** 4575
- **Total Posts:** 3

---

## [Question #1] Kate (@Kate)
*Posted: 2024-09-19T21:21:48.096Z*

Hi all. I am reading in a file, looping over all lines, and sorting in to arrays based on size of volumes indicated. Ultimately, this is so I can pipette with different tip sizes. I then need be able to return the size of each array. But HSLArrLib VarArrGetSize requires you to indicate a row or index number in the parameters. Which is exactly what I am trying to return. Is there maybe a different library for this?  
![Screenshot 2024-09-19 at 2.21.13 PM](images/4575_001_35b270ec9afd864ba465d9beca27d6cd718136d4.png)

---

## [Reply #2] Gareth Price (@Gareth)
*Posted: 2024-09-19T21:36:12.854Z*

There is a GetSize step in the same place as declare array etc. Its a core function.

Or in HSL, you can do array.GetSize();

---

## [Reply #3] Kate (@Kate)
*Posted: 2024-09-19T21:40:13.402Z*

OMG amazing! didn’t even think to look in regular steps. Thanks so much!

---
