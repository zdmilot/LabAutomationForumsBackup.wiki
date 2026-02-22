# Get Height from Touch-Off Position of Channels (Seek Z-Bottom Height)

- **Topic URL:** https://labautomation.io/t/get-height-from-touch-off-position-of-channels-seek-z-bottom-height/6510
- **Topic ID:** 6510
- **Total Posts:** 9

---

## [Question #1] partyparrot (@partyparrot)
*Posted: 2025-08-28T19:15:31.924Z*

Is there a way to use touch-off with the channels and output the height at which it detected the bottom of the well?

Also, I found a submethod library called ‘Vantage Channel Movement’ that has a ‘Search Z’ function. [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) , is there any documentation on what this does exactly? Could this be used to essentially have the channels look for the bottom of a well?

I’m trying to think of a creative way to write a validation script that can determine if there has been any teaching drift in the Z-direction which tends to happen between repairs to the instrument sometimes. Thanks!

---

## [Reply #2] partyparrot (@partyparrot)
*Posted: 2025-09-15T15:40:07.669Z*

[@NickHealy\_Hamilton](/u/nickhealy_hamilton) Is there anyone who can help with this?

---

## [Reply #3] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-09-15T16:27:21.714Z*

Hi [@partyparrot](/u/partyparrot) ,

I have a function that can return the Z heights that were measured when using a touch off aspiration / dispense. It is currently set up for STAR, but not Vantage. What instrument type do you have?

The Search Z function is used for the PlateStackCounting function in STAR Tools and would not help you with the task that you are trying to do.

---

## [Reply #4] partyparrot (@partyparrot)
*Posted: 2025-09-15T16:28:19.978Z*

We have a Vantage. Would it work on a Vantage?  
Could you share that function with me?

Thanks!

---

## [Reply #5] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-09-16T13:40:43.849Z*

Hi [@partyparrot](/u/partyparrot) ,

The example method which contains the library can be downloaded from the link bellow:

![](images/6510_001_7a001b4c2d7272ed7ed81d03ccfaefa3d8a92e90.png)
[Hamilton](https://download.hamiltonsupport.com/wl/?id=J39MOzitmRfYphIadzuTMyWkA6I6RJb2)

### [Get Touchoff Z Height 250915.pkg](https://download.hamiltonsupport.com/wl/?id=J39MOzitmRfYphIadzuTMyWkA6I6RJb2)

The function will return the Z height that was measured when touch off was used in an aspirate/dispense step. The array will always have the number of index positions per channel but will return 0 if the channel does not have a tip loaded on it.

[![image](images/6510_002_0cc0ad2763d381c3021447603737b8918f018675.png)

image946×376 30.6 KB](images/6510_002_0cc0ad2763d381c3021447603737b8918f018675.png "image")

[![image](images/6510_003_56da988ec8b4d5846a80e97ae6f93f2248279e96.png)

image510×507 14.3 KB](images/6510_003_56da988ec8b4d5846a80e97ae6f93f2248279e96.png "image")

The method is written in reference to a STAR, but the library was updated to work with both STAR and Vantage.

---

## [Reply #6] partyparrot (@partyparrot)
*Posted: 2025-09-16T18:08:21.573Z*

Thank you so much!

Out of curiosity, is there something like a touch-off but for X and Y coordinates? Like for a side touch?

---

## [Reply #7] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-09-16T18:10:39.699Z*

Hi [@partyparrot](/u/partyparrot) ,

There is not. That is not a measured value but instead pulled from the labware definition.

---

## [Reply #8] Pascal Houtzager (@Pascal)
*Posted: 2025-09-17T05:56:19.090Z*

[@BrandonBare\_Hamilton](/u/brandonbare_hamilton)

just for the sake of curiosity (It never killed anyone, except for a cat) wouldn’t it be possible to use the VM command and then, when er62 is triggered, calculate the height? Like used in several teaching methods? (Veriplate for example?)

---

## [Reply #9] Patrick (@PatrickM)
*Posted: 2025-09-19T12:56:46.631Z*

The teach method which is sometimes used achives this by going up and down in cardinal directions from a given well and measuring the step los in z. It’s sufficiently precise for finding the center of a well and does not endanger the pipetting head (force in x and y is a big no).

---
