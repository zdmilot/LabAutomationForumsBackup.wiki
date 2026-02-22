# Tip type as variables

- **Topic URL:** https://labautomation.io/t/tip-type-as-variables/6545
- **Topic ID:** 6545
- **Total Posts:** 7

---

## [Question #1] PatrickSquizato (@PatrickSquizato)
*Posted: 2025-09-09T11:18:16.358Z*

Hey guys,

I very often get asked to change and test different tips for the same protocol and it’s a very painful process to change tip types at all aspiration and dispense steps. Is there any way to make tips a variable so I can change it whenever I want?

Thank you!

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-09-09T12:58:30.041Z*

Hello,

The Tip type and Dispense Mode drop downs are just filters to make it easier to select a Liquid Class.

[![image](images/6545_001_c31ade70990041cf347adaaa0ff6131026ba17df.png)

image500×146 1.47 KB](images/6545_001_c31ade70990041cf347adaaa0ff6131026ba17df.png "image")

You can use a variable for the liquid class so it could be any tip type - this overrides whatever is set in the Tip Type and Dispense Mode drop downs. Just be sure the tip sequence, which can also be a variable, matches the liquid class.

I hope this helps!

Eric

---

## [Reply #3] PatrickSquizato (@PatrickSquizato)
*Posted: 2025-09-09T17:05:47.250Z*

Thank you!!!

---

## [Reply #4] donxHam (@donxHam)
*Posted: 2025-09-12T14:44:41.836Z*

Hello Eric !  
Thank you for this insight ! I understand how to use a variable for the liquid class, but I can’t figure out how to do the same for the tip sequence. I don’t see how to assign a sequence to a variable so that the right tip is chosen in the right place. Could you please clarify how to set this up?

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-09-12T16:21:24.894Z*

Sure, there are a few ways, but you can use the SeqCopySequence from the HSLSeqLib:

[![image](images/6545_001_a302c67803a71a7350ea427ae04ec2ec67f256f5.png)

image848×490 14.5 KB](images/6545_001_a302c67803a71a7350ea427ae04ec2ec67f256f5.png "image")

You can also make an array of sequences and when you get from the array, it’s assigned to a variable. Or you can put the array directly in the input sequence field and select the index for the sequence you need.

[![image](images/6545_002_d43002ec52c647791194c0773995e998d0ebe6b3.png)

image383×178 4.17 KB](images/6545_002_d43002ec52c647791194c0773995e998d0ebe6b3.png "image")

I hope this helps!

Eric

---

## [Reply #6] donxHam (@donxHam)
*Posted: 2025-09-12T17:48:41.315Z*

thank you !!!

---

## [Reply #7] Patrick (@PatrickM)
*Posted: 2025-09-15T06:45:55.246Z*

I would like to add to Eric’s solutions: The DevLib has the step GetSequence, which allows you to get a sequence by its name. This way (as long as sequences with the respective names are on deck) you can select sequences through variables directly. You are even somewhat dynamic, as the string library allows you to concat variables, so if you have named your sequences in an ordered fashion, you can select them at run time. An example would be Tips\_300 and Tips\_1000, where you can concatenate either “300” or “1000” to the “Tips\_” term.

---
