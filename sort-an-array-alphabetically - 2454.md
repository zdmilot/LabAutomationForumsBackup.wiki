# Sort an Array Alphabetically

- **Topic URL:** https://labautomation.io/t/sort-an-array-alphabetically/2454
- **Topic ID:** 2454
- **Total Posts:** 3

---

## [Question #1] bowlineknot (@bowlineknot)
*Posted: 2023-11-17T01:25:30.413Z*

Hi all,

I tried looking through the few Hamilton libraries I have, but I couldn’t find a sort Array alphabetically function.

Any ideas/pointers?

---

## [Reply #2] Roooo (@Roooo)
*Posted: 2023-11-17T05:36:27.045Z*

The HSLExtensions libraries have a sort function in the array library. I think arrays of strings are sorted lexicographically so if you sort (“ab”, “ba”, Ba") ascending you will get (“Ba”, “ab”, “ba”) because of how upper and lower case characters are compared.

---

## [Reply #3] bowlineknot (@bowlineknot)
*Posted: 2023-11-17T19:27:30.157Z*

Sweet that worked. For some reason I thought it only worked with Integers!

---
