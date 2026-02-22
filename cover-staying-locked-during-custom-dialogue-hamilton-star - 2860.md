# Cover Staying Locked During Custom Dialogue - Hamilton STAR

- **Topic URL:** https://labautomation.io/t/cover-staying-locked-during-custom-dialogue-hamilton-star/2860
- **Topic ID:** 2860
- **Total Posts:** 5

---

## [Question #1] Jackson (@HamiltonUser)
*Posted: 2024-01-29T20:33:36.385Z*

Title basically says it all, it used to be the case that while a method was paused during a custom user dialogue interface, the cover would unlock allowing you to lift it and add tips/replace reagents/add plates etc.

Is this a new feature with VENUS 6 that intentionally prevents the lid from unlocking? If not, does anyone know how I might go about re-enabling this feature?

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-29T20:49:54.846Z*

To my knowledge, nothing has changed with VENUS 6 regarding the front cover functionality. The recommendation has been to use the single-step Lock/Unlock the Front Cover to unlock right before the dialog and to lock afterward.

See below for more info on enabling automatic locking of front cover:

Open the VENUS Method Editor and go to the Menu → Tools → System Configuration Editor. Select ML\_STAR and go to the Instrument configuration section. For the automatic locking of front cover, select Enabled as shown below:

[![image](images/2860_001_1bd1df1d6ea2abf51ce0a1c90382ea9cd975f03d.png)

image1278×694 32.8 KB](images/2860_001_1bd1df1d6ea2abf51ce0a1c90382ea9cd975f03d.png "image")

​In the VENUS method editor, there is a command to Lock/Unlock the Front Cover (Single Step). ​In general, it is recommended to add a Front Cover Lock command at the start of the method, set it to Unlock just before any user output to allow an operator to access the deck, and then immediately set to Lock after.

---

## [Reply #3] Yass (@Yass)
*Posted: 2024-01-31T19:01:45.401Z*

Hi,

With the Venus 6 launcher we noticed a lot of issues related to security. Hamilton local application engineer has advised us to use the lagacy run control and it works a lot better.  
You can try it on your side it can be changed in the parameters.

Regards

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-31T19:07:14.125Z*

Can you please provide some more details on the issues you were experiencing?

Using the new VENUS 6 UI or the legacy run control should not impact the front cover monitoring functionality.

---

## [Reply #5] Jackson (@HamiltonUser)
*Posted: 2024-02-07T21:33:25.632Z*

Thanks, Eric. I will use the single steps to lock/unlock the cover moving forward.

---
