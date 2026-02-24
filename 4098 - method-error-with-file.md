# Method error with file?

- **Topic URL:** https://labautomation.io/t/method-error-with-file/4098
- **Topic ID:** 4098
- **Total Posts:** 7

---

## [Question #1] Kris Beattie (@KrisB)
*Posted: 2024-07-14T23:54:55.347Z*

Hi there,

I am a lab technologist with zero coding background, but i am wanting to create a couple of easy methods on our STAR (Venus 4 software), and am teaching myself to try to do it (with only mild success at the moment).

I am trying to have a reagent volume transfer to 3 vials, at different volumes, at the same time.  
I have input the volumes etc into an excel file. The idea would be to then build on this to create some calibration standards.

However i am getting this error The error description is: C:\Program Files (x86)\HAMILTON\Library\HSLPTLLibImpl.hs\_(13840) : left hand side of expression is not a number (0x23 - 0x2 - 0x4)

![image](images/4098_001_f9e8f00c05e19932d25403f2387b1d54d286f1cf.png)

Hopefully these images load when i submit this! - Note i just had to take out my other images due to being new- so i will try to post them as replies.

It seems like it is having issues with a Library perhaps? but i dont understand what the error is telling me.  
Any ideas as to what i am missing, would be so greatly appreciated!  
This forum is awesome and has helped me figure out some of my other issues- so thank you all for the resource ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #2] Kris Beattie (@KrisB)
*Posted: 2024-07-14T23:56:09.384Z*

this is my method…  

[![image](images/4098_001_5eb6e44f34322ded484f612e0c26227efa84702b.png)

image871×609 40.9 KB](images/4098_001_5eb6e44f34322ded484f612e0c26227efa84702b.png "image")

---

## [Reply #3] Kris Beattie (@KrisB)
*Posted: 2024-07-14T23:57:29.192Z*

And this is the excel, for the volumes i am trying to transfer into a 52 vial rack  

[![image](images/4098_001_df63c6ae236be6a0b1804f83cde0dacbd68a7e63.png)

image500×874 24.4 KB](images/4098_001_df63c6ae236be6a0b1804f83cde0dacbd68a7e63.png "image")

---

## [Reply #4] Sebastian (@SebastianW)
*Posted: 2024-07-15T09:26:03.649Z*

Hey Kris,  
i suggest you should check the type which you read from excel, you can do this via the string library and get the type of your variable in return (int, float, strg).  
I think the problem is that your excel read is a string and you need int or flt type to work with these values - but you can convert thet with the same library.  
Good luck !

---

## [Reply #5] Gareth Price (@Gareth)
*Posted: 2024-07-15T13:47:32.508Z*

You need to handle when there are no values in the dispintvol column, maybe?

---

## [Reply #6] Matt Newsom (@mnewsom)
*Posted: 2024-07-16T13:25:49.198Z*

To expand on this a bit, your error is saying that it expected a number and didn’t get one.

This is because when you’re looping over the file it takes a row and tries to put that row into the variables you defined. In the first row (skipping header) if you take it and assign the cells to values you’d get:  
xls\_MethodID = “TestPlate”  
xls\_PosID = “1”  
xls\_DispIntVol = “”

All of these are strings\* and DispIntVol is expected to be an integer. You can put in your loop a check for what the value type is (string, integer, etc.) and essentially skip the fileRead step for that row with an if/else command.

\*I assume the number is being cast to a string for the posID but tbh I don’t remember how venus handles this

You can also just delete the rows with empty values from the file completely.

With all of that out of the way, you’ll also probably want to build a sequence for the dispenses. Sequences tell the robot where to go (labware and position within that labware). What people will typically do is read through the file, generating the sequences and the volume array, close the file, then run the liquid handling. There’s a library HSLSeqLib that has lots of great helper functions for generating sequences.

For a quick example:  
![image](images/4098_001_caabd836f079abf290d63c4fb9cd0e5bbca5edfc.png)

In this case I’m adding positions to two sequences (seqSource, seqDestination) with labware Ids (strPlateInput, strPlateOutput) and the positions (strInputPosition, strOutputPosition). The labware IDs and positions were read from the file directly. Then the value in the volume (fltVolume) read from the file as well is being added to an array.

When I go to do my dispense, I set up a loop like this making sure that the sequence is incremented correctly (in this case automatically counting it down within the aspirate/dispense steps themselves) and then the volume array is incremented correctly (by adding 8 to the arrayIndex value after the transfer):  
![image](images/4098_002_bd8128535ce67cb04c89f92eac2cc351ad7cb131.png)

Hope this helps!

---

## [Reply #7] Kris Beattie (@KrisB)
*Posted: 2024-07-16T19:41:47.142Z*

Hi Matt,

Thank you! this makes a lot more sense and perfect with the examples.  
I will try some things later today and see how it goes!

Thank you all for your responses.

---
