# Create Dynamic Sequence on Tubes from Worklist

- **Topic URL:** https://labautomation.io/t/create-dynamic-sequence-on-tubes-from-worklist/4707
- **Topic ID:** 4707
- **Total Posts:** 4

---

## [Question #1] Hans-Otto (@yunghans)
*Posted: 2024-10-14T20:00:57.562Z*

Hey all,

There are many similar topics but I couldn’t find a solution to this specific problem, so here we go:

I am trying to generate a dynamic sequence from a work list (shocking, I know).

This works fine for plates, but when it comes to tubes I just can’t make it happen in a simple way, just by many workarounds, and I am sure that there must be a simpler solution out there.

The work list is really simple (.csv) and consists of two columns an index (let’s say 1 to 288) and a sample name.

My problem is that the index is read as alpha numeric, plus that when the index gets bigger than 32 I get an error which says that the positionID (1) on the next carrier (32x tube carrier) is not equal 33 or does not contain this or that. So I can never pass the first sample tube carrier.

Is there a simple way to dynamically create a sequence from an incrementing index based work list on tubes with multiple sample tube carriers?

Thanks a lot in advance!

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-10-14T23:56:12.508Z*

Hi [@yunghans](/u/yunghans) ,

This is an interesting puzzle to solve. The main issue as you mentioned is you cannot use the numeric value from the worklist as the position on the tube carrier, as there is no position 33-96. Off the top of my head, I can think of two ways that you get around this.

1. You determine the carrier number from the position ID and then revert the position ID to the relevant numeric value for the carrier.

- Position IDs 1-32 = Tube Rack 1
- Position IDs 33 - 64 = Tube Rack 2
- Position IDs 65 - 96 = Tube Rack 3

Here is the logic that you can use to make this calculation:

[![image](images/4707_001_887c65cbde6d8d7f61c7dd39285d98cadc33c2b5.png)

image625×575 40.8 KB](images/4707_001_887c65cbde6d8d7f61c7dd39285d98cadc33c2b5.png "image")

![image](images/4707_002_f337d21c4bd9bfc8e2821fd9ed7b6d34dd589e1d.png)

2. You use a reference deck sequence that contains all 96 positions in order, then set that sequence = to the position of the current row being read. This way you can grab the Labware and Position from your reference sequence based on the worklist.

[![image](images/4707_003_4acadc4ddbfb4c5a760dcea06ec2d5eb8004ee58_2_690x463.png)

image1098×737 47.2 KB](images/4707_003_4acadc4ddbfb4c5a760dcea06ec2d5eb8004ee58_2_690x463.png "image")

[![image](images/4707_004_3c4e50386808eeb2593b9512b116c4c7385125e0.png)

image818×472 40 KB](images/4707_004_3c4e50386808eeb2593b9512b116c4c7385125e0.png "image")

![image](images/4707_005_7887b00a8779257969d5f60ccdb0bcb5f2de0afb.png)

---

## [Reply #3] Hans-Otto (@yunghans)
*Posted: 2024-10-15T04:39:33.530Z*

Awesome!  
Thank you so much for the detailed reply.  
Will try this immediately. ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #4] Pascal Houtzager (@Pascal)
*Posted: 2024-10-15T08:21:57.335Z*

Do note that you can optimize this with sorting the sequence.

You can do this on X and Y and it is handy to make the most use of your channels without movements that do not make any sense. Your technicians will ask for it (trust me, they do)

[![image](images/4707_001_f71a9f07870aae395ae5421b70397439a0731021_2_529x500.png)

image804×759 66.1 KB](images/4707_001_f71a9f07870aae395ae5421b70397439a0731021_2_529x500.png "image")

This particular piece of SMT only sorts on X because that is what I am looking for. Also I am not allowed to use any external files, so that’s why the usage of arrays. But you can make this easy for Y coordinates.

Do not forget to start with remove seqA and seqB. But that did not fit on the screenshot ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---
