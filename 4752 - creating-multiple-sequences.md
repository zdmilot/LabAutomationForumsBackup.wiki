# Creating Multiple Sequences

- **Topic URL:** https://labautomation.io/t/creating-multiple-sequences/4752
- **Topic ID:** 4752
- **Total Posts:** 10

---

## [Question #1] Drake (@drake.johnson)
*Posted: 2024-10-22T16:07:43.239Z*

Hi all, pretty basic question as I am still trying to get the hang of our instrument, but is it possible to create multiple sequences for the same piece of labware on Venus? i.e., if I want to pipette onto a plate, perform other separate actions on the deck, then come back to that plate and continue to work on it

---

## [Reply #2] hoai nguyen (@chips-a-hoai)
*Posted: 2024-10-22T18:02:36.294Z*

yes you can. just create multiple sequences and name them differently.

---

## [Reply #3] zachary.milot (@zachary.milot)
*Posted: 2024-10-23T23:50:51.332Z*

I highly suggest using the sequences tool and keeping one sequence per labware. This makes things simpler for small protocols. I would also suggest you evaluating the Automatic vs Manual sequence progression on steps to let you keep your place in a sequence and continue on later in your script!

---

## [Reply #4] Pascal Houtzager (@Pascal)
*Posted: 2024-10-24T08:07:01.117Z*

You can create all the sequences you like on a labware.

However, naming is important. Refrain from SeqA,B → Z

It’s quite handy if you make sequences on the fly (based upon worklists etc) or you want to make a sequence just for a single step. The world is your Oyster! Sequences (and sequence properties!) are the MVP

---

## [Reply #5] Gareth Price (@Gareth)
*Posted: 2024-10-24T08:56:48.805Z*

Curious as to why you suggest this? I’ve never had a problem using multiple sequences referring to the same labware, that’s why they’re separate after all…

---

## [Reply #7] zachary.milot (@zachary.milot)
*Posted: 2024-10-24T14:01:53.094Z*

Oh there’s no problem with having multiple sequences on the same labware and sometimes it’s great, but for @drake.’s implementation where remembering the last used position using a single sequence is absolutely the way to go as this is easier to be dynamic in case modifications are made for the script in the future.

My school of thought is that the least amount of sequence definitions for end plates the better especially to make sure to keep the program simple if you have aims to use barcode/sample tracking in the future!

---

## [Reply #8] Drake (@drake.johnson)
*Posted: 2024-10-24T14:34:12.828Z*

Thanks for the responses all! However, these are the current sequences my deck has, but I cannot see from any interface on the software how you would add multiple sequences to the same piece of labware? Sorry for the basic question, if it helps we’re currently running Venus 3.  

[![Deck](images/4752_001_1d634e0cea7afb285f895f356b80c35db2e9c0b3_2_690x353.png)

Deck1653×847 128 KB](images/4752_001_1d634e0cea7afb285f895f356b80c35db2e9c0b3_2_690x353.png "Deck")

---

## [Reply #9] hoai nguyen (@chips-a-hoai)
*Posted: 2024-10-24T15:30:08.928Z*

![Screenshot 2024-10-24 at 8.29.00 AM](images/4752_001_a55646a37b4e7ca4a8132c7d32a73b39537a024f.png)  
add the HSLSeqLib library from your methods.

---

## [Reply #10] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-10-24T16:16:45.703Z*

Hi [@drake.johnson](/u/drake.johnson) ,

You can create new sequences within the deck layout by following the steps below:

1. Click on **Clear Selected** to ensure nothing else is highlighted
2. Highlight the labware and positions that you want to create a sequence for
3. Click on **Save As…** to save your sequence to a new name

[![image](images/4752_001_2b3d6478691d348f55cee14176fd39c99717fba4_2_690x340.png)

image1215×599 96.4 KB](images/4752_001_2b3d6478691d348f55cee14176fd39c99717fba4_2_690x340.png "image")

After the sequence is made, you can sort it or edit it by double clicking the sequence and using the window that pops up afterwards. Make sure to select **OK** and then **Save** if you do make edits.

[![image](images/4752_002_f70edec8deb04d25e06d3186fa91b64e9a1fe981_2_690x434.png)

image1192×751 53.8 KB](images/4752_002_f70edec8deb04d25e06d3186fa91b64e9a1fe981_2_690x434.png "image")

Standard sorting for labware is **X Ascending** and then **Y Descending**.

Afterwards save the deck layout and the sequence will become available within your method.

---

## [Reply #11] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-10-24T16:21:14.435Z*

I uploaded the VENUS three programmer’s manual [here](https://download.hamiltonsupport.com/wl/?id=l6tOLuktgUQd3IqPa3cp3NcFFsRi7DRN). Refer to section 8 for how to create sequences.

---
