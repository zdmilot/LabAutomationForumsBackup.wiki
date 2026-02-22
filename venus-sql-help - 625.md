# VENUS SQL Help

- **Topic URL:** https://labautomation.io/t/venus-sql-help/625
- **Topic ID:** 625
- **Total Posts:** 13

---

## [Question #1] Samuel Mohler (@smohler)
*Posted: 2022-10-21T18:42:54.312Z*

[@NickHealy\_Hamilton](/u/nickhealy_hamilton),  
[@DanHartman\_Hamilton](/u/danhartman_hamilton)  
[@AlvaroCuevas\_Hamilton](/u/alvarocuevas_hamilton)  
[@WilliamCham\_Hamilton](/u/williamcham_hamilton)  
[@ChristianHafele\_Hamilton](/u/christianhafele_hamilton)  
[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)

VENUS Question is getting a little cluttered so starting a new thread.

What is the SQL command for me to widdle this example csv file down to just the number of numbers of rows where column `baz` is 10 < `(baz)` <=100.

([Link to Example File](https://filebin.net/rmyxrz0wqp3rbxv9))

SELECT COUNT(\*) FROM [sql\_dummy\_file#csv] WHERE (10 < (baz) AND (baz) < 100)

[![Screen Shot 2022-10-21 at 2.41.26 PM](images/625_001_12ca5eb1aa9dd7ed47303946fdf0d27fe3bd8534_2_435x500.jpeg)

Screen Shot 2022-10-21 at 2.41.26 PM1032×1186 168 KB](images/625_001_12ca5eb1aa9dd7ed47303946fdf0d27fe3bd8534_2_435x500.jpeg "Screen Shot 2022-10-21 at 2.41.26 PM")

And I get the error  
For reference I’ve tried and I get error  
`Data type mismatch in criteria expression`

P.S.  
**WOW** Welcome [@AlvaroCuevas\_Hamilton](/u/alvarocuevas_hamilton) I feel us users see your name all over ***everything*** in VENUS!

---

## [Reply #2] Stefan Golas (@Stefan)
*Posted: 2022-10-21T18:48:41.027Z*

Good note on the Venus Questions thread. I think I’ll keep the existing thread but move some of the conversations to their own threads, while tagging/ sub-categorizing those as being under Venus Questions

---

## [Reply #3] Samuel Mohler (@smohler)
*Posted: 2022-10-21T19:01:08.143Z*

[@Stefan](/u/stefan) doesn’t it still astound you Biomek, TECAN, or the other liquid handler company support haven’t jumped on board yet. I’ve personally heard of multiple start-up labs leaning to HAMILTON just because they heard of this forum!

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-10-21T19:08:37.848Z*

[@smohler](/u/smohler) - You were not far off!

See the syntax hardcoded directly in the command string parameter input in the image below., and pasted here for convenience:

“SELECT \* FROM [sql\_dummy\_file#csv] WHERE [baz] > 10.0 AND [baz] <= 100.0”

[![image](images/625_001_acaeeebc17369fc7336184f01e4a440d29b3070d.png)

image690×727 18.3 KB](images/625_001_acaeeebc17369fc7336184f01e4a440d29b3070d.png "image")

This will allow you to only read the fields of data that ascribe to your criteria. The COUNT identifier in SQL is used to simply return the number of rows that meet the criteria, and that syntax is a little different.

Hope this helps!

---

## [Reply #5] Samuel Mohler (@smohler)
*Posted: 2022-10-21T19:14:40.040Z*

Wait I could directly just return the number of rows as well?! Mind if I ask how I could do that also?

I was literally just going to iterate over this and count…

---

## [Reply #6] Samuel Mohler (@smohler)
*Posted: 2022-10-21T19:26:26.280Z*

I am still getting

`Data type mismatch in criteria expression`

---

## [Reply #7] Stefan Golas (@Stefan)
*Posted: 2022-10-21T19:36:19.845Z*

I think a few of them are lurking and figuring out what to make of the site and how to best engage with it. Ultimately I think just engaging with the community ad-hoc will produce massive benefits whether or not they go in with a formalized plan. The forum is a pool of customers who are eager to tell you what they want. The value in terms of market research seems pretty clear.

I’m also very optimistic about the value in helping customers with some of the troubleshooting support questions we get. If a startup has a robot and they get some critical information that helps them program that robot, that may have long-term effects on the growth of that customer’s business. A customer who is really good at writing robot code is also likely to become a big customer down the line once their business expands. Automation is ***that*** important to success, and I think a lot of people here will agree.

Being good at selling robots is good, being good at helping your customers grow their business so they can afford to buy more robots is even better.

---

## [Reply #8] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-10-21T20:29:13.722Z*

[@smohler](/u/smohler) - [Here](https://download.hamiltonsupport.com/wl/?id=SVjS8Q0PHbuIEbWUEek4HYdIyZWDVFdi) is a link to a pkg containing examples that parse your file for count, as well as the original query. Hopefully this reference can rectify whatever is throwing your SQL/file open error.

The syntax for retrieving just the count is as follows:

“SELECT COUNT (\*) AS TotalQualifiedData FROM [sql\_dummy\_file#csv] WHERE [baz] > 10.0 AND [baz] <= 100.0”

Using a file open command, you essentially instantiate a temporary field that will receive the total number of data fields that match your criteria. In this example case, we are using “TotalQualifiedData” as a temporary header, where the read variable t\_intTotalData receives this count value after reading from the file.

[![image](images/625_001_ba08ebb48f8c8d5761a04699bd0a568dd1e07238.png)

image690×727 20.3 KB](images/625_001_ba08ebb48f8c8d5761a04699bd0a568dd1e07238.png "image")

[![image](images/625_002_bd90acd17841f2324e7a04790a2689914a2e0c3c_2_546x500.png)

image873×799 56.7 KB](images/625_002_bd90acd17841f2324e7a04790a2689914a2e0c3c_2_546x500.png "image")

---

## [Reply #9] Samuel Mohler (@smohler)
*Posted: 2022-10-21T20:49:21.519Z*

Still no luck, I selected the file using the GUI and hardcoded the file path to and got this both times.  

[![Screen Shot 2022-10-21 at 4.48.18 PM](images/625_001_30f3b6d72f5ef03c61ad2bfe53ec8ab34cccd0a8_2_690x231.jpeg)

Screen Shot 2022-10-21 at 4.48.18 PM1920×645 108 KB](images/625_001_30f3b6d72f5ef03c61ad2bfe53ec8ab34cccd0a8_2_690x231.jpeg "Screen Shot 2022-10-21 at 4.48.18 PM")

---

## [Reply #10] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-10-21T21:01:54.479Z*

Would you mind providing a link to a pkg of your method? I’m not quite sure what parameter is null, and would need to trace the values.

---

## [Reply #11] Samuel Mohler (@smohler)
*Posted: 2022-10-21T21:35:22.112Z*

The screenshot is me running the pkg you provided me. The error screen is superimposed on top of the trace log.

I was just confirming that what you had worked on my machine which is seemingly doesn’t.

Could this me a version or csv encoding thing? We are indeed using the same csv file I uploaded earlier.

---

## [Reply #12] Samuel Mohler (@smohler)
*Posted: 2022-10-21T21:41:13.619Z*

Line 5 is the file open command you have in your med.

---

## [Reply #13] Nick Healy (@NickHealy_Hamilton)
*Posted: 2022-10-21T22:47:15.222Z*

OK - I was able to reproduce the issue, and it appears to be a quirk between how VENUS handles file scripting between excel and CSV, as it pertains to this particular style of SQL query.

The reason why it was working on my machine was because the schema of the CSV (from the previous query test) was cached and at the same read location, and enabled the SQL query to work as the column format was known from the schema file. When I removed the schema file, this SQL scripting action was no longer supported.

Apparently, when calling this particular SQL command (for a CSV file) the schema must be known before the file open command containing this type of command string. I.e. the file must have been previously opened and read in an upstream command.

For an excel file, this query will work on the first read. All handling the same, except changing the syntax regarding table name (Sheet1 in this case):

“SELECT COUNT (\*) AS T FROM [Sheet1$] WHERE [baz] > 10.0 AND [baz] <= 100.0”

I was not aware of this quirk until now, so apologies for leading you directly into an error.

In summary, for CSV, I would not recommend using this technique to retrieve a row count, as it requires upstream handling to work. I would do similar to what you mentioned, opening the file using the original query and then retrieving the count by looping over the file and retrieving the final value of the loop index from the read loop.

For excel, this works as intended.

---
