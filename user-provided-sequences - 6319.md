# User provided sequences

- **Topic URL:** https://labautomation.io/t/user-provided-sequences/6319
- **Topic ID:** 6319
- **Total Posts:** 11

---

## [Question #1] PatrickSquizato (@PatrickSquizato)
*Posted: 2025-07-18T17:23:46.351Z*

Hey guys,

Is it possible to create a GUI that permits the user to create sequences by clicking into the labware wells right in the begining of the protocol?

---

## [Reply #2] Matt Newsom (@mnewsom)
*Posted: 2025-07-18T17:49:53.453Z*

I think you could use the HSLTipCountingLib for this:  

[![image](images/6319_001_be9548accc9f8972e17b7efbf78aea1889254504.png)

image759×600 29 KB](images/6319_001_be9548accc9f8972e17b7efbf78aea1889254504.png "image")

[![image](images/6319_002_aab1f58ad6397e2648e41830e1f5a69ea247c871.png)

image1141×281 6.73 KB](images/6319_002_aab1f58ad6397e2648e41830e1f5a69ea247c871.png "image")

Might have to zoom in on the portion of the deck with the sequence to really be able to see it though.

edit: I copied the first and second images at different times so that’s why the seq numbers are different ![:person_facepalming:](https://labautomation.io/images/emoji/twitter/person_facepalming.png?v=13 ":person_facepalming:")

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-07-18T18:15:45.887Z*

The Plate Editor library provides a nice interface to do what you’re asking! It’s on the Library downloads [here](https://download.hamiltonsupport.com/wl/?id=QnhBQGzaPH15110R1VhxHW7FdrRqGzeu).  

[![image](images/6319_001_0e6a3a1ca9b12f44dd933aa59333324a6fe60bdb_2_690x344.jpeg)

image1431×714 83.3 KB](images/6319_001_0e6a3a1ca9b12f44dd933aa59333324a6fe60bdb_2_690x344.jpeg "image")

---

## [Reply #4] Hans-Otto (@yunghans)
*Posted: 2025-07-29T22:11:40.553Z*

Plate Editor library Example with files: Anyone out there who could provide an example .txt, .csv or .xlsx file? They were not included in the demo i believe and I cant get this part to work. ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=14 ":slight_smile:")

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-07-31T22:14:14.179Z*

See [this link](https://download.hamiltonsupport.com/wl/?id=ZCdVgcDRjxUk6Jszz7jPnP2ZZmWtyhwi) for an example csv. The trick is that column 1 has to have the barcodes and column 2 has to be the well ids.

So for this example file:

[![image](images/6319_001_e685368bb8a41e952b20602e4fdac317874d60f9.png)

image211×122 1.15 KB](images/6319_001_e685368bb8a41e952b20602e4fdac317874d60f9.png "image")

You’ll see this in the UI:

[![image](images/6319_002_7347affa19ff9b043f13a7192ee9ce91cabc5be8_2_690x345.jpeg)

image1722×861 137 KB](images/6319_002_7347affa19ff9b043f13a7192ee9ce91cabc5be8_2_690x345.jpeg "image")

---

## [Reply #6] Hans-Otto (@yunghans)
*Posted: 2025-08-01T07:57:02.208Z*

Thanks!  
Got it working with Excel Right away but couldnt Get the csv to work.  
Both working fine now!![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=14 ":slight_smile:")

---

## [Reply #7] Hans-Otto (@yunghans)
*Posted: 2025-08-04T11:51:02.058Z*

Is there an equivalent to the Plate Editor Library, but for tubes?

---

## [Reply #8] Myrto (@TheodoraMyrtoNYC)
*Posted: 2026-01-08T18:08:30.058Z*

Hi [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton),

Is there a way to disable sorting of the output sequence for the selected wells?

The tool works great overall, but we’ve run into a rare use case where a user needs to cherry-pick columns in a specific order. While this could be handled by reading from a CSV, the method was originally built without requiring a LIMS-generated file, and I was hoping to keep it that way.

---

## [Reply #9] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2026-01-08T20:27:37.783Z*

Sorry for missing this, but no, there is not a visual library for tubes like this. One could use custom dialogs or vector custom dialogs to make something with similar functionality.

---

## [Reply #10] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2026-01-08T20:29:22.704Z*

No, the sorting is built into the executable unfortunately. Actually, it may not sort, but simply be removing the wells that aren’t selected.

---

## [Reply #11] Patrick (@PatrickM)
*Posted: 2026-01-09T14:03:19.755Z*

I would recommend adding another dialog that asks for the column numbers in the order they should be processed in. Starting from there you can sort the sequence in many different ways to achieve your desired order of processing. It’s a kot of work to replace something that can easily done via worklist, though.

---
