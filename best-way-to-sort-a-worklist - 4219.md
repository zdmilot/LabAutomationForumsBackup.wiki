# Best way to sort a worklist?

- **Topic URL:** https://labautomation.io/t/best-way-to-sort-a-worklist/4219
- **Topic ID:** 4219
- **Total Posts:** 11

---

## [Question #1] Logan Riegel (@Lriegel)
*Posted: 2024-08-01T19:51:28.272Z*

Right now my method is set-up to create a sequence from the worklist the user uploads, as well as a volume array and a barcode array. However, the problem is that if the worklist is sorted by row instead of by column, the dispense is quite slow.

I know there are libraries that can sort sequences, or even sequences + 2 arrays. However, I anticipate that at some point I will have more than 2 arrays that I need to sort with the sequence, so this could be very limiting. Is there another way to sort a worklist by well, such that it is tabular?

I should mention that I am working with Venus 4, on the Hamilton STAR

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-08-01T22:16:11.338Z*

Hi [@Lriegel](/u/lriegel) and welcome to the forum!

If you wouldn’t mind sharing a little more context regarding the data you anticipate managing against the sorted sequence positions, I could provide some thoughts.

Thanks.

-Nick

---

## [Reply #3] Logan Riegel (@Lriegel)
*Posted: 2024-08-07T20:38:40.768Z*

Hi Nick,

Sorry for my delayed reply.  
I anticipate having a worklist containing a source plate and destination plate using the following fields: position, labware ID, volume, barcode, and compound number.  
The sequence + array sorting in STAR channel tools has also been giving me issues because of the way it truncates the arrays to be equal to the channel number

Thank you for your help,  
Logan

---

## [Reply #4] Pascal Houtzager (@Pascal)
*Posted: 2024-08-08T07:40:19.198Z*

There are a few libs that make it possible to sort your sequence

SequenceSortV3  
HSLExtentions → Sequence

---

## [Reply #5] Logan Riegel (@Lriegel)
*Posted: 2024-08-08T19:23:47.380Z*

Hi Pascal,

Thank you for your reply. I checked the HSL Extension > Sequence, but I’m having trouble finding the sort function.  
Is SequenceSortV3 a different library? I can’t seem to find that one either.

Thanks again,  
Logan

---

## [Reply #6] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-08-08T19:42:21.897Z*

There are a few posts on the forum about sorting sequences. Check out one of the original posts below:

![](images/4219_001_1720_2.png)
[Library Downloads? (Requests)](https://labautomation.io/t/library-downloads-requests/40/82) [Hamilton (Venus)](/c/hamilton-venus/7)

> Hi Yass,
> Yes, there are many sequence libraries! The SequenceTools\_V4 and its predecessors are submethod libraries that were developed and optimized by field applications specialists over the years. That submethod library has been incorporated and further optimized in the [STAR Tools suite](https://download.hamiltonsupport.com/wl/?id=XoCJWguPY7b9izjKUO524jQ2iRIu7Hbd) of submethod libraries - specifically the STAR Channel Tools smt. Moving forward, I am encouraging the team to contribute to this set of tools as opposed to creating “one-off” libraries and am advocating that …

---

## [Reply #7] Logan Riegel (@Lriegel)
*Posted: 2024-08-08T19:56:21.413Z*

Hi Eric,

Thanks for your reply. I have some follow-up questions about the seq sorting, but I can post them to that original thread.  
However, I’m not looking to sort the sequence, ideally I’d like to sort the entire worklist within Venus, that way the user does not need to open up a separate program beforehand in order to sort the worklist. It would be easy enough to create something like that in python, but from what I could tell, there’s not a way to nest python scripts within a Venus method, even with Pyhamilton

Thanks,  
Logan

---

## [Reply #8] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-08-08T20:03:29.533Z*

Have you considered using a SQL statement for sorting your worklist? There are posts and examples you can find on the forum.

![](images/4219_001_48.png)
[VENUS SQL Help](https://labautomation.io/t/venus-sql-help/625/8) [Hamilton (Venus)](/c/hamilton-venus/7)

> [@smohler](/u/smohler) - [Here](https://download.hamiltonsupport.com/wl/?id=SVjS8Q0PHbuIEbWUEek4HYdIyZWDVFdi) is a link to a pkg containing examples that parse your file for count, as well as the original query. Hopefully this reference can rectify whatever is throwing your SQL/file open error.
> The syntax for retrieving just the count is as follows:
> “SELECT COUNT (\*) AS TotalQualifiedData FROM [sql\_dummy\_file#csv] WHERE [baz] > 10.0 AND [baz] <= 100.0”
> Using a file open command, you essentially instantiate a temporary field that will receive the total number of data fields that match …

---

## [Reply #9] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-08-08T21:04:20.482Z*

Hi [@Lriegel](/u/lriegel) ,

Just so that I have context. Are you looking to sort the whole file so that you can write an output with the extra values you also want to sort? Or are they being used for something down the line? I have a couple of ideas on how this could be done using STAR Tools sorting, but it depends on what the other values within the file are needed for.

At base for pipetting, the Source position, Target position and Volume are the only parts that are needed which even if the file has these in row format, STAR Tools would sort the sequences and volumes to be in the fastest way.

Now the easiest way to sort a worklist in a way that would useable for pipetting would be to read the whole file and use the Alpha Numeric Conversion library (comes with STAR Tools) to convert the position id from alpha numeric to numeric. I would read the input file and write a local copy of it with one extra column being the converted numeric value. I typically write these local copies to the log folder. So, it would look something like this:

[![image](images/4219_001_7034e7c6b1f0e6b51e9f42f515554cecdb4a7800.png)

image572×639 37.8 KB](images/4219_001_7034e7c6b1f0e6b51e9f42f515554cecdb4a7800.png "image")

**Creation of the well index:**  

[![image](images/4219_002_3c1174948552936786b948440ae6e7d61bee4cb6.png)

image834×562 17.8 KB](images/4219_002_3c1174948552936786b948440ae6e7d61bee4cb6.png "image")

From there, you can open your temp file and sort by SOURCE\_PLATE ASC, WELL\_INDEX ASC and that should sort the worklist in labware and column order.

[![image](images/4219_003_878897f049afc40a4926b0030aa3f7c939cfa9e5.png)

image520×598 16.9 KB](images/4219_003_878897f049afc40a4926b0030aa3f7c939cfa9e5.png "image")

---

## [Reply #10] Logan Riegel (@Lriegel)
*Posted: 2024-08-12T14:34:31.141Z*

Hi Brandon,

Thank you so much for your answer! This is exactly what I wanted to do, but I was not sure how to do it! ![:smiley:](https://labautomation.io/images/emoji/twitter/smiley.png?v=12 ":smiley:")  
I appreciate your detailed response, and the screenshots are a huge help.

Thanks again,  
Logan

---

## [Reply #11] Logan Riegel (@Lriegel)
*Posted: 2024-08-12T14:35:07.653Z*

Thank you for your answer, I’ll take a look!

---
