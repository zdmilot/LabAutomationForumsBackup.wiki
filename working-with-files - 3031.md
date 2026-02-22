# Working with files

- **Topic URL:** https://labautomation.io/t/working-with-files/3031
- **Topic ID:** 3031
- **Total Posts:** 7

---

## [Question #1] Oleksandr (@Oleksandr)
*Posted: 2024-02-22T11:33:05.857Z*

Hi ALL!

Could you please help me to work with worklist without Load and Match function?  
I have files such as

![image](images/3031_001_94aa76b52db1cfb3aa3859fe28502d53405e8126.png)

It could be more than 1 dest plate or 1 source plate. I just rename them on the deck and that’s all. In general I just change the file and run the method.

Is there any options to do it that somebody of you can tell me with an example, please What comand I need, what to write… something like this…

---

## [Reply #2] Gareth Price (@Gareth)
*Posted: 2024-02-22T14:31:44.811Z*

Hi, have you looked at the File Open/Read and SeqAdd steps?

---

## [Reply #3] Oleksandr (@Oleksandr)
*Posted: 2024-02-22T15:02:55.070Z*

I have, but still don’t understand how it works…

---

## [Reply #4] Gareth Price (@Gareth)
*Posted: 2024-02-22T16:17:48.777Z*

Does this help? There are lots of different ways to approach this. To use a number instead of A1,B1,C1 etc as I have it, you’d probably need a previously made, static sequence and you don’t need the dynamic sequence stuff.

[![image](images/3031_001_e60c1f4ca5edb575b3535dd0c0a8d48574947ce2_2_538x500.png)

image1257×1167 115 KB](images/3031_001_e60c1f4ca5edb575b3535dd0c0a8d48574947ce2_2_538x500.png "image")

---

## [Reply #5] Oleksandr (@Oleksandr)
*Posted: 2024-03-11T20:13:35.777Z*

Sorry for delay. I will try to do asap, just one quastion. What if I have more then one S1? for Example 11 source and one DEST?

---

## [Reply #6] Gareth Price (@Gareth)
*Posted: 2024-03-12T09:59:50.835Z*

Well it’s just more of the same… If you have 11, then you could probably make use of arrays of sequences, and iterate over those, rather than individually dealing with specific sequences, but exact implementation is going to depend on what you want and what you have got. Have you gone to the Hamilton Training?

---

## [Reply #7] Oleksandr (@Oleksandr)
*Posted: 2024-03-12T10:02:01.472Z*

Ok then, I will try  
Unfortunately not, that’s a little expensive for my Company

---
