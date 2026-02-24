# Sequence Library question

- **Topic URL:** https://labautomation.io/t/sequence-library-question/1868
- **Topic ID:** 1868
- **Total Posts:** 3

---

## [Question #1] Starrif2263 (@Starrif2263)
*Posted: 2023-07-20T15:11:29.718Z*

Hello,  
I have always been confused with the SeqCopySequence and SeqOperatorAssignSeq function in the Sequence Library. Both step seems to accomplish the exact same thing. When should SeqCopySequence be used over the other?

Thanks.

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-07-20T16:42:05.872Z*

I am not sure that there is a difference. None that I have ever observed at least. They both yield sequences with identical total, current and end positions as well as name and labware data.

My best guess is that one of the extra functions might be a holdout from a much older version of VENUS or Vector, which is no longer needed and was never removed in order to maintain compatibility with older methods.

For what it is worth, I have used about a billion SeqCopy calls over the years for various purposes with no issues or limitations.

-Nick

---

## [Reply #3] Starrif2263 (@Starrif2263)
*Posted: 2023-07-21T22:33:21.316Z*

Thanks Nick,  
Glad to hear that. It always felt like i was missing something by using SeqCopySequence rather than SeqOperatorAssignSeq.

Cheers!

---
