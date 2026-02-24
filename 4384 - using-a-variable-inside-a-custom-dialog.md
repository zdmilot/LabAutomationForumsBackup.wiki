# Using a variable inside a Custom Dialog?

- **Topic URL:** https://labautomation.io/t/using-a-variable-inside-a-custom-dialog/4384
- **Topic ID:** 4384
- **Total Posts:** 6

---

## [Question #1] NFred (@NFred)
*Posted: 2024-08-21T07:10:41.422Z*

Hi. I am building a multi-plate normalization protocol, and my vision is to first ask the user how many plates we are working with, and after that looping over a Custom Dialog prompt to ask for each plate’s input file.

So how can I accomplish something like “Please choose the input file for [intNumberOfPlates]”? On each iteration changing the displayed number to match with which number plate we are currently choosing. The help file for the Custom Dialogs in quite sparse.

Also having a bit of a hard time wrapping my mind around how to go from there: should I make a new Sequence into which the samples from each plate get added to? I’m thinking of having a maximum of 96 samples at first.

Thanks!

---

## [Reply #2] Matt Newsom (@mnewsom)
*Posted: 2024-08-21T14:02:20.655Z*

First part is pretty simple.

For a dialog that prompts the user for a number of plates you could set something up like this:  

[![image](images/4384_001_e35af167724ec91b10ca3f5c8deba879433b79c9_2_690x459.png)

image1011×673 46 KB](images/4384_001_e35af167724ec91b10ca3f5c8deba879433b79c9_2_690x459.png "image")

The initial value is retrieved from int\_maxPlate and then the dialog box replaces that value with whatever is chosen. So this snippet would show 5 when the method is run, then if you traced it out after it would be whatever is set in the numerical value.

Then in the second dialog box you mentioned, you could set it up in a loop as such:

![image](images/4384_002_9d77a9e51c569f6f7eb6e8df3f0c53649d48475d.png)  
The Str library allows you to concatenate a message together which is passed in to the text box within the dialog itself:  

[![image](images/4384_003_790ac0ed0cee5e5ce0e69a6ced83a6c829bf6088.png)

image1003×453 33.2 KB](images/4384_003_790ac0ed0cee5e5ce0e69a6ced83a6c829bf6088.png "image")

  
and gets updated with whatever the loop counter says each time it’s run:

![image](images/4384_004_2f0a128256b31c04b5251b0a172fc65264e0788b.png)

For the second part, I would probably just make one sequence (e.g. seq\_dispense) and one volume array (arr\_fltDestVol). If you’re going from a reservoir with a buffer, the aspirate sequence is already handled. If you’re cherry picking from a source to a destination, the aspirate portion would probably come from a file, so you’d have to add that in.

Basically, once the user puts in their file, it will go through it and add the pieces to the dispense sequence and the volume array. Then they’re prompted for the next file and it processes through that until you hit the max plates they defined.

This method assumes you have positions on deck with IDs of “SamplePlate1” “SamplePlate2”… and so on until your max setup.

[![image](images/4384_005_9cfa843cae801571e3073c2c1c981ccd7c773a81_2_479x500.png)

image738×770 53.6 KB](images/4384_005_9cfa843cae801571e3073c2c1c981ccd7c773a81_2_479x500.png "image")

Hope this is clear! The file stuff is just a skeleton example and there’s no pipetting steps included here.

---

## [Reply #3] NFred (@NFred)
*Posted: 2024-08-22T05:47:26.121Z*

Thanks so much [@mnewsom](/u/mnewsom) ! ![:raised_hands:](https://labautomation.io/images/emoji/twitter/raised_hands.png?v=12 ":raised_hands:") I will dig into this today.

---

## [Reply #4] NFred (@NFred)
*Posted: 2024-08-22T10:45:23.410Z*

I got the first part in order but the use of variable sequences feels a bit cryptic to me. How do I “connect” a variable sequence to an actual deck “labware” sequence?

Thanks again ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #5] Matt Newsom (@mnewsom)
*Posted: 2024-08-22T13:21:17.318Z*

That’s part of the labware ID component.

In my layout for this, I would have something like the following:

[![image](images/4384_001_5d33278fde264dec3948f5f5f8ac3b80db06b06f_2_688x500.png)

image1095×795 48.3 KB](images/4384_001_5d33278fde264dec3948f5f5f8ac3b80db06b06f_2_688x500.png "image")

where the SamplePlate# is the labware id for each of the plates that are possible to dispense to. The loop on that first bit, where it’s concatenating the loopCounter1 variable to the str\_destPlateName which gives you a string (str\_plateID) that you can use as the labware id.

Every time it goes through it adds the new loop counter to the end of that so you end up with a string that references  
SamplePlate1  
SamplePlate2  
and so on. These labware IDs must match what’s in your layout. As you build the sequence (SeqAdd function), it takes the result from the concatenation (str\_plateID) and the position it reads from the file (file1\_dest\_well) and adds it to the sequence which in this case is just called seq\_dispense.

The final seq\_dispense would look something like  
**Labware** - **Position**  
SamplePlate1 - A1  
SamplePlate1 - B1  
SamplePlate2 - A1  
SamplePlate2 - B1  
SamplePlate3 - A1

Using this would look something like:

[![image](images/4384_002_aa9a351e64181725a22a759866ad3ecf283bb7b8.png)

image736×424 29.5 KB](images/4384_002_aa9a351e64181725a22a759866ad3ecf283bb7b8.png "image")

This assumes you’re aspirating from a buffer trough with the sequence defined in the layout (which is why we’re not incrementing that sequence - manual counting) and you’re incrementing the seq\_dispense in the dispense step (automatic counting). Then the volume is taken from the array you made when reading the file and that array index is incremented with every loop at the end.

Note: I didn’t simulate this so there may be errors ![:face_with_spiral_eyes:](https://labautomation.io/images/emoji/twitter/face_with_spiral_eyes.png?v=12 ":face_with_spiral_eyes:")

---

## [Reply #6] NFred (@NFred)
*Posted: 2024-08-23T05:58:55.296Z*

Thanks so much again ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---
