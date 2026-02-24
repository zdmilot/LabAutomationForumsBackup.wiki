# Syncing tip data between VoV SMT commands and traditional commands

- **Topic URL:** https://labautomation.io/t/syncing-tip-data-between-vov-smt-commands-and-traditional-commands/6587
- **Topic ID:** 6587
- **Total Posts:** 6

---

## [Question #1] Mike Mueller (@mueller68)
*Posted: 2025-09-16T21:18:17.363Z*

Hi,

I am fine-tuning a script on Vantage that heavily uses the VoVPipetting\_Controller commands. Some of these commands have multiple steps built in (e.g. double aspirate) and there is some fine tuning I am looking to do, which I am using traditional single step commands - tip pick up, aspirate, dispense, tip eject, to perform.

The VoVPipetting\_Controller commands manage the tip handling internal to the commands, which is convenient. But what I am finding is when I pair these commands up with the original single step commands, they don’t seem to stay in sync regarding tip management.

For example, I use the 50 uL tip with the 8-channel arm in my script using the traditional commands. If I run two columns, two times on a destination plate, the sequence increments and it goes across the 4 columns of tips as would be expected. Later, there is a VoVPipetting\_Controller command also using 50 uL tips. Here, rather than trying to pickup tips from column 5, it attempts to pick them up from Column 1.

Even if I adjust the sequence position for the tips directly, the VOVPipetting\_Controller command does not then start at column 5. It wants to start a column 1, seemingly unaware of the managed tip sequence being incremented. I can recover during the run, but I would like to correct this so it is not starting at the beginning of the box again.

It looks like the VoVPipetting\_Controller is managing tips differently from how the traditional commands use the MlStar50uLTipWithFilter sequence. How can I go about updating the current position it thinks it should be for that set of tips / what is the best way to sync the tip handling between the sequence incrementing that happens with the individual commands and what seems to be largely internally managed with the VoVPipetting\_Controller commands?

Thank you,  
Mike Mueller

---

## [Reply #2] Pascal Houtzager (@Pascal)
*Posted: 2025-09-17T05:54:32.466Z*

Hi [@mueller68](/u/mueller68)

I am not familiar with this controller, but knowing it is US made, it is simply the Single Steps build into a SMT.

Can you share a logfile of your run, be mindfull of sequences and sequence counting. Check if some steps have " automatic counting" on whilst you intent to have " manual" and such.

The solution is always simple, don’t overthink ![:smiley:](https://labautomation.io/images/emoji/twitter/smiley.png?v=14 ":smiley:")

---

## [Reply #3] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-09-17T13:21:57.552Z*

Hi [@mueller68](/u/mueller68) ,

The VoVPipetting\_Controller is likely a custom library that was generated as part of an over-all framework or a standalone library for a specific task. Without a pkg of the method/library it is difficult to advise how to address the issue.

---

## [Reply #4] Mike Mueller (@mueller68)
*Posted: 2025-09-17T19:03:59.959Z*

I am making some adjustments to a Save As copy of the KAPA RNA Hyperprep Method to accomodate the labware the client is working with. Which from the notes looks like it originated in Bonaduz with Tomi Bahr-Ivacevic and Enrique Bayo.

The VoVPipetting\_Controller seems to be a widely utilized library for Hamilton NGS Script development.

My best guess is that the issue is that this library is using some other sequence to keep track of the tip consumption, rather than the built-in managed tip sequences like “MlStar50ulTipWithFilter”. But the question is, which sequence would it be using? Looking through the variable list in the script, there doesn’t seem to be one that would match to the 50 uL tips other than this managed sequence.

I did some further digging today into the VovPipetting\_Controller submethod library. It looks like it is using a library called STAR Tip Tools, and that it is using the TipCounter\_Write command to write the status of the 50 uL tips to a sequence called t\_seqTips50 and has a tip counter t\_strTipCounterNameTip50. But these sequences only appear present in the VoVPipetting\_Controller and don’t appear accessible in the higher level method. The tip counter itself is present in the main method.

My thinking is to write the position of the managed tip sequence to the tip counter, which seems like it would likely work, except for the different scopes of the variables. The submethod has it doing the following 3 steps:

1. STAR\_TIP\_TOOLS: TipCounter\_Write(ML\_STAR,t\_seq\_Tips50,t\_str\_TipCounterNameTip50)
2. Sequence: Get Current Position (t\_seq\_Tips50)
3. Sequence: Get End Position (t\_seq\_Tips50)

So one issue I run into here is if I write the sequence that I have from the main script to the tip counter name using the TipCounterWrite, it will end up getting overwritten by t\_seq\_Tips50 sequence since the submethod VoVPipettingController runs this TipCounterWrite as well. Then it will get the start and end posiitons from t\_seq\_Tips50 which is not updated in the main method which is why it is not able to synchronize.

So it would seem what I would need to use the t\_seq\_Tips50 sequence in the main script, which would mean I would have to make it global instead of local. Is there another way of doing this? I would prefer not to edit the VoVPipetting\_Controller.smt so that there are not branched versions of this.

Thank you,  
Mike Mueller

---

## [Reply #5] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-09-17T21:15:11.926Z*

Hi [@mueller68](/u/mueller68) ,

If you could post a link to an export of the VoVPipetting\_Controller.smt that would help.

Since this appears to be part of the NGS Vantage Framework, there may be other components like a DataController to handoff the input sequences at the beginning of the method that is then handled internally.

This also means that the tip sequence is not updated using the deck layout global sequence which is the reason why functions outside of the controller are not seeing updates to the tip sequence. Typically, these kinds of controllers use a ReadTipCounter command to get the current state of the tip sequence, pick up tips, WriteTipCounter to update.

In theory, you should be able to do this same technique as long as you have the tip counter that it is using outside of the framework function.

I can only speculate however without seeing the functions you are using.

---

## [Reply #6] Mike Mueller (@mueller68)
*Posted: 2025-09-18T13:53:14.657Z*

Hi Brandon,

Last night I changed the approach I was using and recoded it a different way and I believe it is working now.

Yes, you are absolutely right the issue I was running into is related to the disconnect between the DataController tip management and the global sequence tip management.

Thanks for your help.  
Mike Mueller

---
