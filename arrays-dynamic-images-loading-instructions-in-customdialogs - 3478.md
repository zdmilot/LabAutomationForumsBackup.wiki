# Arrays/dynamic images/loading instructions in CustomDialogs

- **Topic URL:** https://labautomation.io/t/arrays-dynamic-images-loading-instructions-in-customdialogs/3478
- **Topic ID:** 3478
- **Total Posts:** 4

---

## [Question #1] l (@Not-So-EasyBlood)
*Posted: 2024-04-18T22:05:46.820Z*

Hey friends - I’ve got a modified easyBlood method that has a pretty weird target-tube loading setup that is dependent on the source tubes that get loaded. I think it is going to be confusing/annoying for operators, so I want to make a custom dialog box that displays a dynamically-built image of which tubes should be loaded into each carrier. My first thought was to pass it an array of boolean values that would check/uncheck dialog boxes to match the required tube setup, but it doesnt look like you can pass arrays into a dialog box? Anybody have any handy tricks for deck loading instructions like that?

---

## [Reply #2] Me (@luisvillaautomata)
*Posted: 2024-04-19T19:01:03.556Z*

Your username is incredible lmaoooo.

---

## [Reply #3] Matt Newsom (@mnewsom)
*Posted: 2024-04-23T13:20:02.793Z*

Do you have a mock-up of what you’d like to do?

With the custom dialog box you can export, edit the .xaml file, then re-import it. Handy for updating variable names, box names, or fine tuning positions.

exporting dialog:  
![image](images/3478_001_ae8473b61fe9d60573e19ce557325b35a6e9a84e.png)  
editing in notepad++ (or whatever):  

[![image](images/3478_002_980d041f231a74c98e1172ba69efb4cf2040c2f8_2_345x36.png)

image1351×144 15.2 KB](images/3478_002_980d041f231a74c98e1172ba69efb4cf2040c2f8_2_345x36.png "image")

---

## [Reply #4] Bradley Bare (@BirdBare)
*Posted: 2024-04-23T19:05:13.466Z*

Well hot dog that is cool!

---
