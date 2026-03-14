# Convert Boolean to String

- **Topic URL:** https://labautomation.io/t/convert-boolean-to-string/510
- **Topic ID:** 510
- **Total Posts:** 4

---

## [Question #1] Stefan Golas (@Stefan)
*Posted: 2022-10-05T20:30:10.766Z*

I can’t find a way to convert a boolean into a string. Is this in the StrLib library, or somewhere else? I couldn’t find it there.

---

## ~~[Reply #2] Eric Sindelar (@EricSindelar_Hamilton)~~
*Posted: 2022-10-05T20:58:57.453Z*

~~Try the [HSL Extensions](https://download.hamiltonsupport.com/wl/?id=u6bxygzPtlyvfDI8r1ehU5fKHFJA06LC) Core library. That has a number of Convert commands:~~

[![image](images/510_001_8810558676606f77a29a059dccf0f042d53a20b2.png)

image786×593 19 KB](images/510_001_8810558676606f77a29a059dccf0f042d53a20b2.png "image")

---

## [Reply #3] Stefan Golas (@Stefan)
*Posted: 2022-10-05T21:09:08.959Z*

Thanks!!

---

## ~~[Reply #4] DanHartman_Hamilton (@DanHartman_Hamilton)~~
*Posted: 2022-10-05T21:28:36.575Z*

~~To add to what Eric said, converting any boolean to a string in VENUS will output the string as a 1 (true) or 0 (false), since VENUS recognizes the data type as an integer. Other options to perform this conversion are the HSL default 'IStr()' command, the HSLStrLib's 'StrIStr()' command, or HSLUtilLib2's 'ToString()' command. All of these are default libraries/functions available on install.~~

---
