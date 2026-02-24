# Venus Tips Off

- **Topic URL:** https://labautomation.io/t/venus-tips-off/3655
- **Topic ID:** 3655
- **Total Posts:** 5

---

## [Question #1] Ortiz (@silvioo)
*Posted: 2024-05-16T23:19:33.249Z*

Is there a quick way to trigger a ‘tips off’ into specified wells/locations? I’m just starting to learn Venus and often run into issues/errors during the run. I would like to save the tips and place back to their origin for retesting.

---

## [Reply #2] Huajiang Wei (@Huajiang)
*Posted: 2024-05-17T05:59:34.115Z*

remove default wast block from deck layout (or remove all its properties), and add following properties to the labware when you want to put tip.

[![image](images/3655_001_0746558a25edcc59cb123cbaf5c615874ea3f7ed_2_690x320.png)

image1770×822 62.2 KB](images/3655_001_0746558a25edcc59cb123cbaf5c615874ea3f7ed_2_690x320.png "image")

For MPH, you need other properties, you can find these in your deck or in the programmer manual

---

## [Reply #3] Cole Ponsi (@cponsi)
*Posted: 2024-05-17T15:45:16.212Z*

What version of Venus are you running? You should be able to select where you want to drop tips from either a radio button (in regular steps) or a dropdown menu (in the eject tip single step). In either case, an option should appear to select the sequence where you want to drop the tips. You shouldn’t have to modify your default waste properties for this. As long as your eject sequence is compatible with the state of your tips, this should work fine.

---

## [Reply #4] Ortiz (@silvioo)
*Posted: 2024-05-17T21:35:49.471Z*

I am running Venus 4. Thanks I will give look into this.

---

## [Reply #5] Ortiz (@silvioo)
*Posted: 2024-05-17T21:36:00.936Z*

Thank you, I will give this a try!

---
