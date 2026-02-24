# Mapping files: is it possible to display a volume pipetted rather than the total volume in a target?

- **Topic URL:** https://labautomation.io/t/mapping-files-is-it-possible-to-display-a-volume-pipetted-rather-than-the-total-volume-in-a-target/1299
- **Topic ID:** 1299
- **Total Posts:** 3

---

## [Question #1] Connor Sharps (@CSharps)
*Posted: 2023-03-29T16:18:22.677Z*

Let’s say I dispense into a target plate from a source reservoir and generate a mapping file. It can show the source name, target name, and the volume now in the target. If I dispense again from a different source into the same target and generate another mapping file, the volume displayed is the total volume of the two dispenses.

I would instead like to see the volume dispensed in that second step rather than the total volume in the target from this pipetting step and any previous ones.

Does anyone have any suggestions?

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-03-29T18:48:31.085Z*

There isn’t an option to adjust the behavior of the default mapping files to only track a specific volume dispensed (just the total volume in the well as you’ve noted). One workaround that I have implemented was to use the Remove Labware function found in the Data Handling Steps followed by a Set Laware Barcode just prior to the transfer of interest. That would essentially delete the data from the sample tracking database and then add the labware back in. It would then only record the next transfer. A bit clunky and could add more complexity to the method depending on your setup, but like I said, it has worked for me in the past!

The other options would be to modify the file after it has been generated or use your own custom file handling to create a report.

-Eric

---

## [Reply #3] Connor Sharps (@CSharps)
*Posted: 2023-03-30T14:53:58.127Z*

This worked; thank you for your help! ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---
