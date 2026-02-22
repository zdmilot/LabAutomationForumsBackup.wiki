# Venus Path Planning/ Cross-Contamination Avoidance

- **Topic URL:** https://labautomation.io/t/venus-path-planning-cross-contamination-avoidance/4927
- **Topic ID:** 4927
- **Total Posts:** 5

---

## [Question #1] Stefan Golas (@Stefan)
*Posted: 2024-11-07T16:52:10.084Z*

Is there any library for specifying the paths of pipette channels in Venus? Or intermediate points to move to between commands? Our deck is arranged in a configuration where the path of pipette channels crosses over a media container. This would be super useful for us to avoid.

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-11-07T18:35:29.225Z*

Hi [@Stefan](/u/stefan) ,

[STAR Tools :: Channel Tools](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FSTAR%20Tools%20Demo%20240507.pkg&mode=grid&download=1) library contains functions to use Travel Lanes to have the channels align to a specific location before moving left or right in X.

[![image](images/4927_001_f383a60faa39879c684d7c0b2c6805b1c1bcecff.png)

image489×606 16.9 KB](images/4927_001_f383a60faa39879c684d7c0b2c6805b1c1bcecff.png "image")

---

## [Reply #3] Stefan Golas (@Stefan)
*Posted: 2024-11-07T18:45:33.762Z*

Sweet thanks!! So useful

---

## [Reply #4] KennyT (@KennyT)
*Posted: 2025-05-16T16:37:40.163Z*

Hi,

I’m resurrecting this thread to ask a follow-up question! I’ve found these travel lane commands very useful for reducing fly-over cross contamination risk in my application. Is it possible to define a travel lane within the deck layout that is not the front or back of the instrument? For example, if I had a deck layout where Position 3 of the plate carrier will always be empty, could I have some of the pipettes fly over this part of the deck instead of the front or back? The only option available that I see is to define ghost labware in the .lay file and use the default “channel move to position command” but was wondering if there was an alternative solution or a travel lane command that could input a variable path/sequence?

[![image](images/4927_001_b30a21e2cec6d5a4063a004578a40063678c3fc6.jpeg)

image726×462 132 KB](images/4927_001_b30a21e2cec6d5a4063a004578a40063678c3fc6.jpeg "image")

---

## [Reply #5] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-05-16T19:01:46.692Z*

Hi [@KennyT](/u/kennyt) ,

Currently what you mentioned is the only option for this particular ask, but I can look into adding a “lane registration” as an option in the library.

---
