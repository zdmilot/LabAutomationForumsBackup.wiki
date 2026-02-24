# COGNEX PROGRAMMING

- **Topic URL:** https://labautomation.io/t/cognex-programming/5577
- **Topic ID:** 5577
- **Total Posts:** 7

---

## [Question #1] fireck (@fireck)
*Posted: 2025-02-19T13:51:38.947Z*

We are trying to figure out how to code our cognex to scan a tube twice . Our cognex is programmed to scan the barcodes on our tubes to make sure the correct samples are on the rack, however in our procedure, we sometimes want to use the same sample so we need the cognex to scan it again. It can’t do that right now. Is there a multi-scanning feature? thanks.

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-02-20T14:16:53.167Z*

Can you provide some more clarification on your use case? When you first scan the barcodes of the tubes, those values and their positions can be stored (like in an array) which can be referenced throughout the method. If there is a need to re-scan to confirm nothing has changed, then the carrier could be unloaded and loaded again to be re-scanned.

If you could specify your platform and the Cognex setup, that would be helpful as well. We have several Cognex options so I’d like to confirm - a picture would likely suffice!

Thanks,

Eric

---

## [Reply #3] fireck (@fireck)
*Posted: 2025-02-24T16:37:40.760Z*

Hi! We have a Macro that is imported to our Hamilton Star that includes barcodes that cognex is scanning to ensure the right tubes with these barcodes have been loaded. On this list barcodes might appear twice because we need to use a tube twice. For example we might have 3 barcodes on the list but only have 2 tubes loaded. We are not sure how to get the congnex to scan a tube twice so it matches up.  

[![IMG_7063](images/5577_001_4f4ef77e73f6c3015e9c734731576c52754ba092_2_375x500.jpeg)

IMG\_70633024×4032 1.67 MB](images/5577_001_4f4ef77e73f6c3015e9c734731576c52754ba092_2_375x500.jpeg "IMG_7063")

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-02-25T22:09:11.404Z*

I do not think scanning the barcode twice in this situation is necessary. If you scan it once, you know the barcode and position for what was physically loaded onto the system. These values can be placed into an array. When you import the list of what to test, it could have multiple entries to transfer from the same barcoded sample(s). You can reference the array to confirm the tubes were loaded, build a sequence for the pipetting, etc.

There are several posts about worklisting and barcode matching on the forum. Here’s a thread that provides example methods on approaches you can implement.

![](images/5577_001_48.png)
[Check Duplicated Barcodes](https://labautomation.io/t/check-duplicated-barcodes/2650) [Hamilton (Venus)](/c/hamilton-venus/7)

> Hi
> I hope this topic find you well!
> We rarely have this issue but i would like to add into my method some strategy to check if the loaded barcodes contains duplicated entries. We have methods where we compare barcodes between different racks or loaded labware versus worklist, however, we don’t have any method checking for duplicates in the same labware or sequence.
> I tried the following strategy: Load (smart step), store loaded barcodes (from samples) in an array using loop. From here i trie…

---

## [Reply #5] fireck (@fireck)
*Posted: 2025-02-26T14:14:03.039Z*

Thank you!

---

## [Reply #6] fireck (@fireck)
*Posted: 2025-02-26T15:51:12.650Z*

Could this also be used to make sure position of tube and barcodes match? Thanks

---

## [Reply #7] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-02-26T16:27:31.538Z*

Yes, it can!

---
