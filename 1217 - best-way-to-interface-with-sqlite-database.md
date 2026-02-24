# Best way to interface with SQLite database

- **Topic URL:** https://labautomation.io/t/best-way-to-interface-with-sqlite-database/1217
- **Topic ID:** 1217
- **Total Posts:** 6

---

## [Question #1] Zach (@Zach)
*Posted: 2023-03-14T17:06:16.844Z*

Hi,

I want to do things like insert/update/select on a customized SQLite database. Is there a HSL library for doing this? [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) do you have any documentation or guides for this?

I have seen that there are things like VectorDB database libraries, but I am more interested in running my own SQL queries on SQLite.

Thanks so much!

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-03-14T18:23:58.922Z*

[@Zach](/u/zach) - I am not 100% sure if VENUS has been specifically used directly with SQLite before, but I believe this can be done using a standard file open command (file type ‘All Files’) in method editor, so long as you properly construct a connection string to establish a connection your specific database, as as well as a command string that structures the query. The final section of this [slide deck regarding database integration](https://download.hamiltonsupport.com/wl/?id=0zUuGQ7nObDUE7TMl7GbHJg4H2BdWo7G) contains more info, but the other sections may be helpful as well.  

[![image](images/1217_001_3c9fde892686f0a76582ad7d0e12f160e97e9274_2_431x500.png)

image701×813 153 KB](images/1217_001_3c9fde892686f0a76582ad7d0e12f160e97e9274_2_431x500.png "image")

More info for SQLite connections strings can be found here:  
<https://www.connectionstrings.com/sqlite/>

Typically people will use VENUS to perform SQL queries using an excel table or a csv as a database, where the command string queries are constructed per typical SQL syntax, but direct database integration is supported as well. In addition to the other deck linked, this deck on [Using SQLStatements and Relational Databases in VENUS](https://download.hamiltonsupport.com/wl/?id=Ls67rHF8815HDnurAa1gJwNZAvT2WUf8) may also be helpful. The content may be old news for you, but could be helpful for others that follow and see this post in the future. In that spirit, here is an [example method](https://download.hamiltonsupport.com/wl/?id=tbrPMBXgdJx76QYrrLhdBYWquOqROpYN) highlighting different types of SQL queries from files.

Hope this helps.

-Nick

---

## [Reply #3] hoai nguyen (@chips-a-hoai)
*Posted: 2023-03-14T21:17:05.589Z*

REST APIs ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #4] Zach (@Zach)
*Posted: 2023-03-15T03:26:46.442Z*

[@NickHealy\_Hamilton](/u/nickhealy_hamilton) does this mean I should be able to run the “File: Open” command with an “INSERT” statement if I want to insert data into the database?

---

## [Reply #5] William Cunningham (@WilliamCham_Hamilton)
*Posted: 2023-03-15T17:01:56.994Z*

Hi [@Zach](/u/zach),

That is correct. Have you reviewed the presentations in the links Nick provided? They go rather in depth on the implementation and examples. Particularly, the slide deck regarding database integration shows the syntax and application, including the use of INSERT, UPDATE, DELETE, SELECT, etc., but essentially the **File:Open Command String** field will support any SQL statement you could use in a standard query/non-query in something such as MS SQL Server Management Studio. That command string is executed when the “file” (database connection) is opened, so doing a **File:Open** followed by a **File:Close** will result in the command being executed and subsequently closing the database connection. With this approach, it does mean that you either want to aggregate multiple INSERTs into a single statement or you would need to Open and Close the “file” over and over again to execute a series of INSERTs, which could result in fairly long run times, especially if you have Method View open in Run Control.

---

## [Reply #6] Xin (@sunx68)
*Posted: 2025-11-13T19:28:19.776Z*

![](images/1217_001_48.png) NickHealy\_Hamilton:

> Using SQLStatements and Relational Databases in VENUS

Hello Nick,  
This is very helpful, but I have a follow up questions, am I able to connect the database through REST API?

---
