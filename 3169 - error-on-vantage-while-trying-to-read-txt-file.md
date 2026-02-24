# Error on Vantage while trying to read .txt file

- **Topic URL:** https://labautomation.io/t/error-on-vantage-while-trying-to-read-txt-file/3169
- **Topic ID:** 3169
- **Total Posts:** 2

---

## [Question #1] Nadia  (@kalomorich)
*Posted: 2024-03-12T18:30:24.486Z*

I am getting this error while trying to open a file to read.  
![Screenshot 2024-03-12 at 2.27.15 PM](images/3169_001_67ee76cd083853fe98a3f89aa127839e8807886d.png)

What does this error mean?

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-03-12T19:27:16.354Z*

Hi [@kalomorich](/u/kalomorich),

This error occurs when the file being read is empty, or if using a SQL query, then the target of the query is empty/key-value pairing is broken/the SQL syntax is incorrect. A file which only contains Column Headers is also considered empty, like the image below:

![image](images/3169_001_91e2b63af3caf0e8089a7f8a34217fa8f06bb31b.png)

For the error text specifically, the “records” the error refers to are the data in the input file. Files are read from the “current record” which exists between the BOF and EOF, so if either of those return True during a read call, then an error is produced. BOF and EOF stand for “Beginning of File” and “End of File” respectively.

Thank you,  
Dan

---
