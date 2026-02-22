# How to abort a method on the custom dialog?

- **Topic URL:** https://labautomation.io/t/how-to-abort-a-method-on-the-custom-dialog/1712
- **Topic ID:** 1712
- **Total Posts:** 5

---

## [Question #1] Nat (@Nat)
*Posted: 2023-06-17T19:08:22.394Z*

Hi all,

How do you abort a method using the custom dialog? For instance, using the default template, the “cancel” button acts the same as the “ok” button in which the method proceed regardless if you clicked the “cancel” or “ok” button. Tried looking it up in the user manual and Help Topics but to no avail. Below is a screenshot of what I mean. Any help is appreciated.

[![Screen Shot 2023-06-17 at 2.50.34 PM](images/1712_001_c685d99eea3bea9b8ea07f3e3d86c6ba3fccba70_2_689x429.jpeg)

Screen Shot 2023-06-17 at 2.50.34 PM1268×790 137 KB](images/1712_001_c685d99eea3bea9b8ea07f3e3d86c6ba3fccba70_2_689x429.jpeg "Screen Shot 2023-06-17 at 2.50.34 PM")

---

## [Reply #2] Daniel Leach (@Optimize)
*Posted: 2023-06-17T19:27:01.441Z*

The “Close/return” field set as “(2) Cancel” needs to be handled in the script,

after the “custom dialog” code, you will need to incorporate an If-Then group to handle the “(2) Cancel” response,

![image](images/1712_001_03e36e081664d71e8d93ad69e3e4e6df510e22f7.png)

i added an example here to force script to abort if the dialog returns the “cancel” selection

---

## [Reply #4] Nat (@Nat)
*Posted: 2023-06-17T20:02:24.581Z*

The usage of the If-Then group makes sense for telling the script to abort upon the “(2) Cancel” response but my next question is how do I initialize the left operand variable, in your example, “rtnDialog”, in the button within the custom dialog?

---

## [Reply #5] Daniel Leach (@Optimize)
*Posted: 2023-06-17T20:35:56.381Z*

create a “new variable”

then in custom dialog script line, set the “return” variable for dialog box to be “rtndialog”

[![image](images/1712_001_a2b8c22b854dd115716f8d68b918c56d4a09d75e.png)

image750×188 13.5 KB](images/1712_001_a2b8c22b854dd115716f8d68b918c56d4a09d75e.png "image")

---

## [Reply #6] Nat (@Nat)
*Posted: 2023-06-17T20:41:58.196Z*

Ah I see now. That answered my question. Thank you so much for the help, greatly appreciated!

---
