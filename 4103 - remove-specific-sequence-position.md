# Remove Specific Sequence Position

- **Topic URL:** https://labautomation.io/t/remove-specific-sequence-position/4103
- **Topic ID:** 4103
- **Total Posts:** 2

---

## [Question #1] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-07-15T16:01:10.364Z*

In order to remove a specific position from a sequence, the default HSLSeqLib library can be used. The function for removing a position is called ‘SeqRemoveAt’ which takes a sequence and index and removes the position at that index:

![image](images/4103_001_e358216c9c71226db3c6d3fca530430e9c68013d.png)

The trickier part is determining the index of the position of interest. There are two ways to go about this. The first technique uses a loop to move through the entire sequence, while retrieving the Labware and Position IDs at the Current Position, and comparing them to the intended position to remove:

[![image](images/4103_002_51571baf4c63360579df8dcafed9b15e522d5bb0.png)

image698×350 24.8 KB](images/4103_002_51571baf4c63360579df8dcafed9b15e522d5bb0.png "image")

The second technique uses the ‘SeqLookupPosition’ function, which uses a sequence, Labware ID, Position ID, starting index, and direction to search the given sequence and return the index of the first instance of that sequence position. Refer to the Help file for information regarding the ‘start’ and ‘forward’ parameters:

![image](images/4103_003_8c04395e21471b44f803eabd81f17f260b672a74.png)

Thank you,  
Dan

---

## [Reply #2] Nat (@Nat)
*Posted: 2024-07-15T17:38:58.765Z*

Hi [@DanHartman\_Hamilton](/u/danhartman_hamilton),

Thank you so much for the help as I greatly appreciate the in-depth explanation! I was aware of the SeqRemoveAt function but I was unsure on how to utilize it for my needs. That being said, I was able to modify your example so that I can remove positions from an original sequence based on other (consumed) sequences, which I will share if anyone is interested.

[![Screen Shot 2024-07-15 at 1.22.26 PM](images/4103_001_a70c2c70daf438ef6d7b72587f6be76c7994b723_2_500x500.jpeg)

Screen Shot 2024-07-15 at 1.22.26 PM984×984 111 KB](images/4103_001_a70c2c70daf438ef6d7b72587f6be76c7994b723_2_500x500.jpeg "Screen Shot 2024-07-15 at 1.22.26 PM")

Basically, the main loop is looping over the consumed sequence to obtain the labware ID and position ID I want to remove in the original sequence (aliquot\_destination). After I define the labware and position ID I want to remove, the original sequence is then looped over until the searched labware and position ID matches the IDs I want to remove. Once it’s removed, then the second loop breaks and it rinses and repeats for the remaining sequence. What is nice about this is that both sequences does not need to have the same sorting pattern to work : )

-Nat

---
