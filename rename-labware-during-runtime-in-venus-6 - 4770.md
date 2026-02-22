# Rename labware during runtime in Venus 6

- **Topic URL:** https://labautomation.io/t/rename-labware-during-runtime-in-venus-6/4770
- **Topic ID:** 4770
- **Total Posts:** 2

---

## [Question #1] Mattias Persson (@mattiasAnocca)
*Posted: 2024-10-24T13:02:31.954Z*

Hi,  
I’m searching for a way to rename the labware on deck during runtime in Venus 6. Can it be done?

We have a dynamic assay with a variable number of input plates with cells that are being split into a variable number of output plates. To be able to make a dynamic loading dialog we would like to rename the plates (labware) on deck to either input or output plates according to what the user selects

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-10-24T15:58:22.361Z*

Hi [@mattiasAnocca](/u/mattiasanocca) ,

[Labware Property Query](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FLabware_Property_Query%20240823.pkg&mode=grid&download=1) has a function that allows this called **ADJUST\_ChangeLabwareId**. Labware names using this technique are no longer constrained by the characters (start with number, include characters like - or space), but the labware name does have to be unique to the deck.

![image](images/4770_001_9a3aa0137c29189300a4f461ad16bedd7ab385b5.png)

**SEQ\_GetDefaultSequence** can be used or you can build your own sequence afterwards.

![image](images/4770_002_0741aa38732c8b84f4eb1fb5729dbabd89c063ae.png)

**NOTE:** Any sequence that referenced the old labware will no longer be valid as the labware no longer exists on the deck.

---
