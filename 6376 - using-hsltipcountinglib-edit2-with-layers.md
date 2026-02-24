# Using HSLTipCountingLib Edit2 with layers

- **Topic URL:** https://labautomation.io/t/using-hsltipcountinglib-edit2-with-layers/6376
- **Topic ID:** 6376
- **Total Posts:** 4

---

## [Question #1] Philip Thatcher (@pthatcher)
*Posted: 2025-08-02T01:35:15.909Z*

I’m attempting to use HSLTipCountingLib Edit2 using a deck layout with layers. In this case, I’ve got 50, 300, and 1000 tips on deck, separated by layers. The tip racks occupy the same template sites but because each capacity is in a separate layer, this does not present problems. This way, I can use a single layout for multiple methods on the same instrument. I’m also using HSLDeckVisualize and Deck Loading Instructions to show and hide relevant labware dynamically at method start. I’ve found that the Deck Layout in the Run Control is updating dynamically at runtime but the layout shown in HSLTipCountingLib Edit2 is fully static, reflecting the view of the deck layout in its last-saved state. Is this correct and if so, are there any workarounds to get the tip selection screen to reflect the current state of the deck?

Thanks in advance!

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-08-04T20:49:16.911Z*

Hi [@pthatcher](/u/pthatcher),

Unfortunately, the HSLTipCountingLib reads the Deck Layout data at the start of runtime and uses that data when displaying the Edit2 dialog. You have two options to avoid issues with avoiding the inability to select tips:

1. Always ensure all layers on the Deck Layout are selected before running a method
2. Switch from the HSLTipCountingLib to the Advanced Tip Management Library, which can be downloaded [here](https://download.hamiltonsupport.com/wl/?id=Ft72khfSSe21CpBnj6pZs6GkQtIWQixt). This is a new style of tip tracking library that has more functionality and uses a different UI so it is not bound by the Deck Layout layers.

Thank you,  
Dan

---

## [Reply #3] Philip Thatcher (@pthatcher)
*Posted: 2025-08-22T04:50:14.990Z*

Hi Dan, sorry for the delay and thanks for the help! I really like this new Advanced Tip Management Library and it seems to fix our issue. I wanted to provide a bit of feedback that would make it more useful. I know this stuff may never get added but figured I’d pass it along just in-case.

1. Surface tip capacity in a more glanceable way. Currently the only way for the user to know what capacity of tips to load is to mouse over the rack in the ‘Deck View’ section and wait for the hover text to appear. Perhaps color-code the racks in the ‘Deck View’ and ‘Stack View’ sections (pink=50, yellow=300, white=1000), and/or add text to the ‘Stack View’ section.
2. Add a ‘Racks to Load’ count alongside the existing ‘Tips to Load’ count, rounded up to the nearest rack.
3. Check that the specified number of tips have actually been selected, allowing the user to retry if fewer than the requested were selected.
4. Add an option to disable the ‘Confirm Loaded Tips’ dialog after clicking ‘OK’

[![Screenshot 2025-08-21 213809](images/6376_001_e4dfa62c6319971c94379aa2b973c882e6bd5822_2_690x460.png)

Screenshot 2025-08-21 2138091208×807 39.4 KB](images/6376_001_e4dfa62c6319971c94379aa2b973c882e6bd5822_2_690x460.png "Screenshot 2025-08-21 213809")

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-08-22T13:50:46.690Z*

Hi [@pthatcher](/u/pthatcher) ,

Thank you for your feedback. We will relay your suggestions to the team working on this library. I can say that suggestion # 4 has already been implemented:

[![image](images/6376_001_faad626e76306dcac1c7af49b551414d76ed1b76.png)

image711×632 28.1 KB](images/6376_001_faad626e76306dcac1c7af49b551414d76ed1b76.png "image")

When you set the value “ShowConfirmationDialog” to false in the ViewSettings.json file, the confirmation will no longer happen when you click Ok on the window.

---
