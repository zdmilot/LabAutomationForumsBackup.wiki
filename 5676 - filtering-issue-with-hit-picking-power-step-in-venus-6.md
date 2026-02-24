# Filtering Issue with Hit Picking Power Step in Venus 6

- **Topic URL:** https://labautomation.io/t/filtering-issue-with-hit-picking-power-step-in-venus-6/5676
- **Topic ID:** 5676
- **Total Posts:** 4

---

## [Question #1] Amanda Emree (@Madclem1)
*Posted: 2025-03-06T20:08:28.102Z*

I am trying to filter a worklist for hit picking. I have 4 cases that are possible within my worklist but may not have everyone.

How do I do error trapping for a step like this when it will not have any filtered results?

For instance, I could use 50 uL tips to asp/disp samples under 50 uL and 300 ul tips to asp/disp samples between 50 and 300 but I might NOT actually have any samples that fall in one of those categories.

This currently just causes the step to error because there is nothing in the sequence but there is no place I can find error trapping to ignore and move onto the next step.

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-03-07T18:57:55.556Z*

Hi [@Madclem1](/u/madclem1),

One option is to wrap the pipetting steps in a conditional statement, which is driven by whether a sequence is empty or not. To determine if a sequence has positions (and how many) available, use the default library “HSLSeqLib” command called “SeqGetTotal”:

[![{EC754538-82E3-40FB-A9F8-04437FF2E87A}](images/5676_001_78f093c996c601b3cd6dc7f6332d4209154e496e.png)

{EC754538-82E3-40FB-A9F8-04437FF2E87A}455×197 9.61 KB](images/5676_001_78f093c996c601b3cd6dc7f6332d4209154e496e.png "{EC754538-82E3-40FB-A9F8-04437FF2E87A}")

The conditional can then be setup to only allow processing in instances where the sequence has more than zero positions available.

Thank you,  
Dan

---

## [Reply #3] Amanda Emree (@Madclem1)
*Posted: 2025-03-12T17:03:19.384Z*

The HitPick function is what generates the sequence. It’s one of the smart function that takes you through a wizard. I don’t loop through the csv line by line in a loop. I have a method that does that but was hoping to write fewer lines of code I think this may be either a missing feature for the command or a bug.

---

## [Reply #4] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-03-12T17:56:24.077Z*

Hi [@Madclem1](/u/madclem1),

Apologies, I didn’t realize this was in regards to the Power Step (which I now see in the title). There is a filter option available in the bottom-left corner of the Data Import section of the Worklist tab. This will bring up a new window that allows selection of rows based on set conditionals (i.e. Volume less than 50).

[![image](images/5676_001_bca8cac6637808120f1fc4fe561cd52b0b1043dc_2_690x357.png)

image1264×655 26.8 KB](images/5676_001_bca8cac6637808120f1fc4fe561cd52b0b1043dc_2_690x357.png "image")

The Hit-Picking Power Step only allows for selection of a single tip type per Step, so to pipette across a full list ranging from 0-300uL would require calling two Hit-Picking steps, one filtering for 50, the other for 300.

[![image](images/5676_002_b3343bdee52552fc0def6ff2dbc993abd3692d34.png)

image942×143 12.7 KB](images/5676_002_b3343bdee52552fc0def6ff2dbc993abd3692d34.png "image")

If filtering is setup correctly, then the Hit-Picking step that contains no transfers (i.e. the worklist doesn’t contain any values less than or equal to 50) gets skipped.

If this is how you’ve setup your method and you’ve confirmed your filters are correctly set, then please share the following:

1. Version of VENUS you are working in
2. Package file of your method OR screenshots of the Hit-Picking Filter windows and your worklist (plus any other screenshot you feel will be helpful).

Thank you,  
Dan

---
