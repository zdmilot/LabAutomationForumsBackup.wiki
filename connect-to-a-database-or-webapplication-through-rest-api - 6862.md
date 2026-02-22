# Connect to a database or webapplication through REST API

- **Topic URL:** https://labautomation.io/t/connect-to-a-database-or-webapplication-through-rest-api/6862
- **Topic ID:** 6862
- **Total Posts:** 3

---

## [Question #1] Xin (@sunx68)
*Posted: 2025-11-13T19:44:47.547Z*

Hello All,  
I am currently using an Excel worklist to pass all the necessary information such as sample id, sample locations, etc. Now, if I want to connect out database which lives on AWS, and it also has web application already, how am I able to access to it by using REST API?

---

## [Reply #3] hoai nguyen (@chips-a-hoai)
*Posted: 2025-11-14T23:59:09.146Z*

The safest way is to create a middleware to for the REST API. This ensures gates unwanted and accidental edits to the record. You can use FastAPI, Flask, Django, etc.

---

## [Reply #4] Stefan Golas (@Stefan)
*Posted: 2025-11-15T14:12:42.188Z*

Im not sure this is strictly a Venus question unless I misunderstand what youre asking. Youre asking how to serve worklist/ sample data from an AWS server over a REST API? Flask is probably the most accessible and fastest way to do that.

---
