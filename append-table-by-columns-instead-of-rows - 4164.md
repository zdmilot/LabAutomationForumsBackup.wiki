# Append Table by Columns Instead of Rows

- **Topic URL:** https://labautomation.io/t/append-table-by-columns-instead-of-rows/4164
- **Topic ID:** 4164
- **Total Posts:** 6

---

## [Question #1] Nat (@Nat)
*Posted: 2024-07-24T15:19:29.778Z*

Hi everyone,

Is there a way to append new columns to a pre-existing .csv file that already contains other columns?

For example, in the beginning of my method, I created File1 to write data into columns X, Y, and Z. Toward the end of the method, I want to reopen File1 and write data into another set of columns labeled as A, B, and C, starting from the first row again.

When I step up my protocol like that, an error occurs since the columns in both instances of opening File1 are not in “same” order for Venus to read from.

I then tried to define all of the columns in the first time of creating File1. That way, I would write in the variables in columns X, Y, and Z and then write in the variables in columns A, B, and C afterward. However, my file ends up looking something like this:

![Screen Shot 2024-07-24 at 11.10.27 AM](images/4164_001_ebf8d55b675c5f8b14c7eccd0e67be6dc88c3076.png)

When I want this instead:

![Screen Shot 2024-07-24 at 11.09.58 AM](images/4164_002_c3dfd3f6e7cadd9ec960896a02482210c6408ce3.png)

I found one way to accomplish this type of append mode by merging two tables into one.

![](images/4164_003_48.png)
[VENUS Questions!](https://labautomation.io/t/venus-questions/314/31) [Hamilton (Venus)](/c/hamilton-venus/7)

> [@chips-a-hoai](/u/chips-a-hoai) If the intention is to merge the contents of two existing csv files into a new csv file, this can be done without a SQL command altogether. Instead, because of the simple underlying formatting of a csv file, you can use VENUS to process a csv file as an ASCII file, where it will process the raw data, per the schema of the csv file. So instead of an excel formatted table, the data fields are processed as comma delimited strings.
> [image]
> Here is a snip of a very simple test method …

However, I was wondering if it is possible to accomplish the same thing without having to create multiple sub-files. Basically, to work with one file alone.

Any help greatly appreciated,

-Nat

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-07-24T19:29:31.517Z*

Hi [@Nat](/u/nat),

Unfortunately, what you are experiencing here is a limitation of structured text files (i.e. .csv/.txt). If you wish to continue to use .csv files, then the techniques shown in the post you linked are your best option. The only way to use a single file would be to store all of the data in arrays from the start of the run until the end, and write all the data at once.

Alternatively, if you were to use an Excel file or Access database, then you could use SQL commands to JOIN tables or UPDATE cells, which is also noted in the post you linked.

Thank you,  
Dan

---

## [Reply #3] Nat (@Nat)
*Posted: 2024-07-25T15:46:14.786Z*

Thank you for the clarification as well as providing alternatives! I am testing out the option of first creating my two files (sheets) in .xls, merging them together, and then converting the merged file as a .csv. However, I am curious on how the JOIN SQL command is structured since I can’t find much information here on the forum.

Edit: Nevermind on the question since I misinterpreted the use case of the JOIN command. The JOIN command works when two separate table shares a column. The tables I have in mind do not share any columns but I believe there is one column that they can share.

---

## [Reply #4] Nat (@Nat)
*Posted: 2024-07-25T18:58:06.624Z*

Apologies for the hassle,

Does the JOIN command depend on the version of Excel we have? I am following the example linked in the original post and, although I am not running into any errors, my two tables are still unmerged at the end. I made other modifications to try to resolve the issue but to no avail. I could be missing something but here is my method for my test run (alongside the two tables I want to merge based on “number”).

[![Screen Shot 2024-07-25 at 2.42.46 PM](images/4164_001_28f95f2434d28a592824fa0d1e8f38d7f0e7822f_2_690x457.png)

Screen Shot 2024-07-25 at 2.42.46 PM978×648 268 KB](images/4164_001_28f95f2434d28a592824fa0d1e8f38d7f0e7822f_2_690x457.png "Screen Shot 2024-07-25 at 2.42.46 PM")

SQL\_command = “SELECT [map].[number], [name] FROM [map] INNER JOIN [report] ON [map].[number] = [report].[number]”

![Screen Shot 2024-07-25 at 2.55.27 PM](images/4164_002_762cd40205af0d4894710faaf802abea91782c95.png)![Screen Shot 2024-07-25 at 2.46.25 PM](images/4164_003_48799288bac05fa5b0d2f6226dedab1cbbb1cabd.png)

---

## [Reply #5] jkhales (@jkhales)
*Posted: 2024-07-29T18:57:13.456Z*

If you are comfortable with python, this is relatively easy to do with `pandas`

---

## [Reply #6] Nat (@Nat)
*Posted: 2024-07-29T22:25:26.633Z*

Now that you mentioned it, I don’t know why I didn’t think of that! Granted I wasn’t aware that it was possible using python script. Only having some experience creating and executing simple scripts in Venus. Well time to experiment on this more ![:eyes:](https://labautomation.io/images/emoji/twitter/eyes.png?v=12 ":eyes:")

---
