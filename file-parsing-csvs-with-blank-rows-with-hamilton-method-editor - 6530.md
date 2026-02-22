# File parsing csvs with blank rows with Hamilton method editor

- **Topic URL:** https://labautomation.io/t/file-parsing-csvs-with-blank-rows-with-hamilton-method-editor/6530
- **Topic ID:** 6530
- **Total Posts:** 3

---

## [Question #1] jwig (@jwig)
*Posted: 2025-09-04T19:08:35.283Z*

I am using a Hamilton StarV.  
Currently, I am having the program read hitpicking instructions from a csv file generated from an excel workbook. However the labworkers often won’t delete blank rows from the end of the csv.

So if I have a csv structured like so, how can I have Venus read this while ignoring the empty rows at the bottom?

```
colname_1, colname_2, colname_3, colname_4,
a,b,c,d
e,f,g,h
a,b,c,d
,,,
,,,
,,,
```

Thanks

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2025-09-04T21:33:31.452Z*

Hi [@jwig](/u/jwig) and welcome to the forum!

Are you processing (file open) the file as structured text or ASCII? Based on your current approach, I’ll be able to tailor a quick example you can implement with minimal changes to your method.

Thanks.

-Nick

---

## [Reply #3] Jordan (@desert_platypus)
*Posted: 2025-09-08T19:23:48.761Z*

I believe it’d be pretty straightforward to handle this by adding conditional logic inside your File: Read loop.

IF (col1 == “” AND col2 == “” AND col3 == “” AND col4 == “”)  
Do nothing (or Loop: Break if this only occurs at the end)  
ELSE  
Process this row as normal  
END IF

If you’re on VENUS 6, you can build multi-part conditionals directly in the GUI (haven’t used it but I know this was an added feature, correct me if I’m wrong, someone).

If you’re on VENUS 4 (like me), you’ll need to either  
Write this as a small HSL block or nest individual IF steps in the GUI, which works, but is messy.

This approach safely ignores empty trailing rows and won’t error out, since VENUS just assigns empty strings when it encounters “,”

---
