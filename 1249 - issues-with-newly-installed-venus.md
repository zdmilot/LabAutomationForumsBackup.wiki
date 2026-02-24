# Issues with newly installed Venus

- **Topic URL:** https://labautomation.io/t/issues-with-newly-installed-venus/1249
- **Topic ID:** 1249
- **Total Posts:** 9

---

## [Question #1] Don (@Donjohnson121)
*Posted: 2023-03-21T10:36:38.397Z*

So I made a simple method because I noticed I was having some simplistic issues in my laptops Venus compared to the one in lab. Its just a file open, 1 column read as a string, loop over the file read and print the string.  
I get the error “Item cannot be found in the collection corresponding to the requested name or ordinal”

So I went to the lab and made the same method and it works, printing the names as it loops. So I took the one that worked on the lab computer and imported it to my laptop with the same csv, and again I get the same error.  
I re-installed and still get the same error, has anyone seen this before?

---

## [Reply #2] Kyle Cook - www.GeNovu.com (@KyleCook_GeNovu)
*Posted: 2023-03-21T12:35:17.188Z*

That error usually means you have a mismatch between the Headers of the file and the expected Headers in the File:Open. I would confirm that you are working with the exact same file and also that your File:Open is defined the exact way for both methods. Look for typos such as "Header " with a trailing space or that the file has header option is checked/unchecked.

---

## [Reply #3] Don (@Donjohnson121)
*Posted: 2023-03-21T16:02:38.335Z*

Thanks for the quick reply!  
Yep I can confirm both methods are the same, and are attempting to import the same csv. The methods and file were imported from the labs computer.

I also created a new method that does similar but with different parameters, it fails on the laptop but when I import it and the csv to the lab computer it runs fine

---

## [Reply #4] Gareth Price (@Gareth)
*Posted: 2023-03-21T16:20:39.957Z*

What are the key differences between the two systems? Same OS? Same version of Venus/Jet?

On your laptop, if you drag in a file open step and go to the column specification helper (below), can you see all your columns etc?

Can you provide the `.pkg` and `.csv`?

[![image](images/1249_001_ba215df00fd29c9cb36b3825bc817ba5180b8f70_2_588x500.png)

image1117×949 32.8 KB](images/1249_001_ba215df00fd29c9cb36b3825bc817ba5180b8f70_2_588x500.png "image")

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-03-21T17:11:15.002Z*

When using \*.csv file format, a schema.ini file is automatically created. This file is used to “record” the data type in each column of the file and the number of columns. This is by design- a text file driver is used to read the \*.csv, the first lines of data are read and the data type is determined. Different drivers are used to access different types of files - some drivers determine the data type internally.

It’s possible that the schema.ini files that were created on each setup are different. This can occur if you are making changes to how the file handling command in regard to the columns and data types. Try copying over the schema.ini file from the system it’s working on (or deleting the existing schema.ini file on the problematic system).

---

## [Reply #6] Don (@Donjohnson121)
*Posted: 2023-03-21T17:41:00.069Z*

Ok thanks everyone! After some troubleshooting I found that the error was only happening when I tried to parse the first column. When swapping columns around the first column always broke the parse. So after checking the column specification helper I see this:

[![image](images/1249_001_e7c98e6e61869e60b78823b64d7f061b2bf9be7b_2_375x500.jpeg)

image1920×2560 1.5 MB](images/1249_001_e7c98e6e61869e60b78823b64d7f061b2bf9be7b_2_375x500.jpeg "image")

It’s adding some symbols to col1’s name which don’t exist when opening the csv in notepad/excel

---

## [Reply #7] guenthej (@guenthej)
*Posted: 2023-03-23T02:56:48.254Z*

Might that be the BOM (byte order mark) character?

[softwareengineering.stackexchange.com](https://softwareengineering.stackexchange.com/questions/372692/should-utf-8-csv-files-contain-a-bom-byte-order-mark)

[![Heinzi](images/1249_001_0a1d1cb2301826aa389ba51fd7d133aa615411e8.png)](https://softwareengineering.stackexchange.com/users/33843/heinzi)

#### [Should UTF-8 CSV files contain a BOM (byte order mark)?](https://softwareengineering.stackexchange.com/questions/372692/should-utf-8-csv-files-contain-a-bom-byte-order-mark)

**standards, unicode, csv, file-formats**

asked by
[Heinzi](https://softwareengineering.stackexchange.com/users/33843/heinzi)
on [07:36AM - 18 Jun 18 UTC](https://softwareengineering.stackexchange.com/questions/372692/should-utf-8-csv-files-contain-a-bom-byte-order-mark)

[en.wikipedia.org](https://en.wikipedia.org/wiki/Byte_order_mark)

### [Byte order mark](https://en.wikipedia.org/wiki/Byte_order_mark)

The byte-order mark (BOM) is a particular usage of the special Unicode character code, .mw-parser-output .monospaced{font-family:monospace,monospace}U+FEFF ZERO WIDTH NO-BREAK SPACE, whose appearance as a magic number at the start of a text stream can signal several things to a program reading the text:
BOM use is optional. Its presence interferes with the use of UTF-8 by software that does not expect non-ASCII bytes at the start of a file but that could otherwise handle the text stream.
Uni...

---

## [Reply #8] guenthej (@guenthej)
*Posted: 2023-03-23T03:00:07.953Z*

Notepad++ can indicate whether or not a BOM is present. Microsoft Excel has export options with and without a BOM.

---

## [Reply #9] Don (@Donjohnson121)
*Posted: 2023-03-23T16:45:26.896Z*

I checked and that was the problem, thanks everyone!

---
