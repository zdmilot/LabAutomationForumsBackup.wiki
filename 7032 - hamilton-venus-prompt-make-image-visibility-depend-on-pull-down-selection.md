# Hamilton VENUS prompt, make Image visibility depend on pull‑down selection

- **Topic URL:** https://labautomation.io/t/hamilton-venus-prompt-make-image-visibility-depend-on-pull-down-selection/7032
- **Topic ID:** 7032
- **Total Posts:** 2

---

## [Question #1] caradonna1 (@caradonna1)
*Posted: 2025-12-18T22:37:21.343Z*

I am using Hamilton VENUS 6.2.1 Prompt Designer. In a single custom prompt I have a pull‑down bound to a numeric variable StartColumn with values 1..12 which controls a “Sequence: Set Position Current” function.

I want to display an image based on the users choice in the above mentioned pulldown.

In the Picture control’s properties I only see a “Visible” checkbox. It allows you to bind to a variable but ideally the choice of the user in the pulldown would be updating while the prompt is open.

1. Is there a way to bind the Picture control’s Visible property to StartColumn or an expression like StartColumn = 3?Processing: Hamilton\_GSD\_12.png…
2. If not, can Visible be bound to a Boolean variable per image, and will it update without closing the prompt?
3. Alternatively, can the Picture control’s image path be bound to a String variable so I can swap a single image at runtime?

Any pointers on the exact property names or settings in VENUS 6.2.1 would be appreciated.

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-12-19T14:34:38.768Z*

Hi [@caradonna1](/u/caradonna1),

Unfortunately, it is not possible to have another object’s properties change based on a specific selection from a drop-down menu without first closing the dialog and binding the selection to a variable to appear in a new dialog. For any object in the custom dialog, there is a tab for Events that lists the available actions for an object which can affect another object’s properties. For drop-down, the only options are Mouse Enter, Mouse Leave, and Selection Changed, so while an object property can change when a user changes the selection, it can’t be based on the value selected (StartColumn doesn’t store the value until the dialog is closed).

[![{0BF18960-F209-402F-89EE-736B5186B6C7}](images/7032_001_ba82f3b8e448f5fe60ee5e0afad724d6bf3eb65a.png)

{0BF18960-F209-402F-89EE-736B5186B6C7}282×300 7.27 KB](images/7032_001_ba82f3b8e448f5fe60ee5e0afad724d6bf3eb65a.png "{0BF18960-F209-402F-89EE-736B5186B6C7}")

To answer your questions directly:

1. Yes, but only by closing the dialog, which will store the selected index in the variable StartColumn, then using logic to toggle a set of booleans each bound to an individual image, then re-opening the same dialog or opening a new one.
2. No, the way to achieve something like this without closing the dialog would be to use radio buttons instead of a drop-down, in which each radio button has an event that sets the target image visible when checked then sets the target image invisibile when unchecked.
3. Yes, the image path can be bound to a variable so a single image changes at runtime. The “Image” property under “General” has a drop-down which allows embedding or linking new images. This will attach the image to the custom dialog, which can later be referenced by a variable that contains the file name of the image of interest (the following text is from the Help file):

[![{FAFD5E61-554A-4004-97B7-FF0F29CE1231}](images/7032_002_fcc3e7b04d9875056dcee820ae5899242be6ef0a.png)

{FAFD5E61-554A-4004-97B7-FF0F29CE1231}477×389 24.4 KB](images/7032_002_fcc3e7b04d9875056dcee820ae5899242be6ef0a.png "{FAFD5E61-554A-4004-97B7-FF0F29CE1231}")

![{CB8736B1-3D9B-4313-8977-C834DC4BA9CA}](images/7032_003_9114a9ea6002e1f8f856a74561efb4066590a6b6.png)

Thank you,  
Dan

---
