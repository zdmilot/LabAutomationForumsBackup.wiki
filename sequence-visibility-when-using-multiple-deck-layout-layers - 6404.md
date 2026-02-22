# Sequence Visibility when Using Multiple Deck Layout Layers

- **Topic URL:** https://labautomation.io/t/sequence-visibility-when-using-multiple-deck-layout-layers/6404
- **Topic ID:** 6404
- **Total Posts:** 3

---

## [Question #1] Automashe (@Automashe)
*Posted: 2025-08-07T17:30:21.069Z*

Hi all, is there a guide or similar that explains the ins and outs of layer linking in Venus on the deck layout? Linking labware to specific layers is easy enough, but sometimes there is strange behavior that I don’t understand. For example, I have a 24 position tube carrier on its own layer, and a 24well plate on its own layer. But if I check the sequence tab, the sequences for the tube carrier will only show up if I have the 24well plate layer active. How is sequence visibility handled with regard to layers and labware linked to these layers?

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-08-07T19:19:58.335Z*

Hi [@Automashe](/u/automashe),

We don’t have a guide that offers much detail on Layer Linking, but in general the rule to be aware of is “any labware or sequence will automatically link to the currently selected layer in the layer list”. For example in my image below, any sequence/labware will be linked with the layer named “50” even if the labware that I’m making a sequence for isn’t linked to that layer:

![image](images/6404_001_4b01f529e56e83a9f62cf43cf6eda8c00b0464ea.png)

In the case of what you’re seeing, it sounds like the “24 well plate” layer was selected while you were making the sequence for “24 tube carrier”. While labware can be easily re-linked by right-clicking on the labware and going to the Layer Linking option in the menu, sequences don’t have that option and need to be deleted then remade while the appropriate layer is selected.

Thank you,  
Dan

---

## [Reply #3] Automashe (@Automashe)
*Posted: 2025-08-08T13:25:44.924Z*

Dan, thanks so much, that clears things up for me and I was able to get my sequence visibility aligned with my layers using what you described above.

---
