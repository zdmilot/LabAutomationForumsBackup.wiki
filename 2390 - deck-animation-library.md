# Deck Animation Library

- **Topic URL:** https://labautomation.io/t/deck-animation-library/2390
- **Topic ID:** 2390
- **Total Posts:** 11

---

## [Question #1] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2023-11-01T17:43:46.832Z*

Hi All,

I just wanted to post a custom library that can animate functions called within a Venus method for a STAR/STARlet or STARplus. It will run anywhere from 10% - 100% of actual speed and runs parallel with the method being run. Animations will be shown on the deck layout and the arm will automatically populate itself based on the configuration of the system being used.

It is recommended to use this library as a means to gather timing information, context for travel lanes, reach restrictions, etc. I would not recommend using it for full workflows or scheduled methods as it does add quite a bit of bulk to the method as it is a hefty library.

An example of the animation can be seen below:

![Deck Animations](images/2390_001_9c54a0be25df42b43d60fbbf5a29d1ec2e5249e2.gif)

This demo can be downloaded from the link below:  
<https://download.hamiltonsupport.com/wl/?id=Yd6xleNi6lZjExkeP8wQukIi4RKCmTpO>

---

## [Reply #2] Lianbiao Cheng (@colobe)
*Posted: 2023-11-02T05:36:22.397Z*

Great work!!!

---

## [Reply #3] Oleksandr (@Oleksandr)
*Posted: 2023-11-02T12:11:54.387Z*

looks awesome!! I have one question, is it possible to see how long the method run? I mean kinda a timer

---

## [Reply #4] Lukas Bromig (@lukas.bromig)
*Posted: 2023-11-03T15:27:18.176Z*

Hi Brandon! Maybe a silly question, but how do I install this? I can’t open it with any unarchiving tool. Do I need to install this

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-11-03T15:36:11.723Z*

Hi Lukas,

It’s a method \*.pkg file so you would import it using the VENUS method editor. It will import the STAR\_Animations smt library and a simple demo method.

-Eric

---

## [Reply #6] Lukas Bromig (@lukas.bromig)
*Posted: 2023-11-03T16:11:17.855Z*

Thanks! Working on a Mac I assumed it was some form of stand-alone package but judging from the screenshot in the original post, it makes total sense, that it’s in Venus.

---

## [Reply #7] Kalpesh Gupta (@Kalpesh)
*Posted: 2023-11-08T01:58:05.256Z*

this is great.

---

## [Reply #8] Brad  M. (@Brad)
*Posted: 2023-11-09T05:25:02.893Z*

This is super cool, [@BrandonBare\_Hamilton](/u/brandonbare_hamilton)! Thanks for sharing!

---

## [Reply #9] Brandon (@Brandon)
*Posted: 2023-11-09T20:33:33.133Z*

Would you recommend the system of use have a Dedicated GPU? it seems like the 3d rendering using only CPU is very taxing on the PC from what im seeing

---

## [Reply #10] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2023-11-09T22:32:15.258Z*

Hi [@Brandon](/u/brandon) ,

It does use a lot of resources since the library runs in parallel while moving labware around after calculations. VENUS is a 32-bit software which limits the amount of memory that can be utilized at one time. The more resources that are taken from the computer, the more lag you are going to notice unfortunately. Running in a VM for example will never be as smooth. When testing this library, I made sure it ran smoothly with the recommended computer configurations so nothing extensive is required.

The library does take into account lag with its calculations of distance over time based on the speed and acceleration of what the arm/channels should be running at. So if it takes it longer to make a calculation, you will see it jump to where it should be at that time. 16 channels for example will look choppier than 8 as it has to calculate more reps between loops. The over-all time should remain consistent though with the calculation compensation, which at the time was my goal.

This being said a supercomputer with a high-end graphics card and processor will always look better than an off the shelf laptop running this library ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #11] Bradley Bare (@BirdBare)
*Posted: 2023-11-10T00:11:33.202Z*

While I will probably never use this due to limitation in how we program methods and that we run with Vantage instrumentation; I do want to say thank you so much for creating these awesome libraries. This is the reason I will always suggest Hamilton liquid handlers to colleagues.

You guys rock!!

---
