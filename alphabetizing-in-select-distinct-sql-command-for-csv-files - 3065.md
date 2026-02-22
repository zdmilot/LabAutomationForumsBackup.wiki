# Alphabetizing in SELECT DISTINCT SQL command for .csv files

- **Topic URL:** https://labautomation.io/t/alphabetizing-in-select-distinct-sql-command-for-csv-files/3065
- **Topic ID:** 3065
- **Total Posts:** 11

---

## [Question #1] Nat (@Nat)
*Posted: 2024-02-26T15:45:26.283Z*

Hello everyone,

I am using the SELECT DISTINCT SQL command for a .csv files and I noticed that it automatically alphabetize the selected distinct variables.

[![Screen Shot 2024-02-26 at 10.31.23 AM](images/3065_001_66ae792ec01dbe79facac0821fe75ff17ba3a093_2_56x250.png)

Screen Shot 2024-02-26 at 10.31.23 AM188×834 12.1 KB](images/3065_001_66ae792ec01dbe79facac0821fe75ff17ba3a093_2_56x250.png "Screen Shot 2024-02-26 at 10.31.23 AM")

![Screen Shot 2024-02-26 at 10.29.15 AM](images/3065_002_5b2436af60641582f91181b578c5f0a649869198.png)

I was wondering if there is a way around this so that the array is built in the same order as the .csv file from top to bottom. Below is my method for opening and reading the file:

[![Screen Shot 2024-02-26 at 10.28.55 AM](images/3065_003_d134435e9741919c3c1939d9cda816977cd8e0a6_2_690x432.png)

Screen Shot 2024-02-26 at 10.28.55 AM958×600 264 KB](images/3065_003_d134435e9741919c3c1939d9cda816977cd8e0a6_2_690x432.png "Screen Shot 2024-02-26 at 10.28.55 AM")

Any help or advices are greatly appreciated!

-Nat

---

## [Reply #2] hoai nguyen (@chips-a-hoai)
*Posted: 2024-02-26T15:53:59.897Z*

is there another column in the table with the order? e.g. “Id”

---

## [Reply #3] Nat (@Nat)
*Posted: 2024-02-26T16:00:00.724Z*

No, there is no other columns in my table with the same header as “sample\_name” nor exhibit that order the array is showing. Also, based from this post, the SELECT DISTINCT command only reads the column of interest.

<https://forums.pylabrobot.org/t/select-distinct-sql-command-not-available-with-csv-files/1651?u=nat>

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-02-26T16:04:52.453Z*

Hi [@Nat](/u/nat) ,

SQL Select distinct will always sort the results and there isn’t a way around that using that technique. If you would like the distinct values but in file order, I would suggest reading the file normally and using a Lookup Function (from **HSLUtilLib**, or **HSLExtensions::Array**) to determine if the value is in your output array and only add it if it doesn’t exist. See the logic below:

[![image](images/3065_001_9aeec36cbbb4649988c6783e8442f32b846d339b.png)

image777×453 35.4 KB](images/3065_001_9aeec36cbbb4649988c6783e8442f32b846d339b.png "image")

**Results:**  
![image](images/3065_002_be29ca5472018f33a7ced2aa374e9dca277aa334.png)

---

## [Reply #5] Nat (@Nat)
*Posted: 2024-02-26T17:20:12.613Z*

Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton),

Thank you so much for the help as it works and definitely fits my need! I do have one more follow up question. Is there a function or way to count the distinct values (e.i. count how many times each value shows up in the column)? Similarly, I have explored using the SELECT COUNT SQL command but not much success with it.

<https://forums.pylabrobot.org/t/venus-sql-help/625?u=nat>

---

## [Reply #6] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-02-26T17:45:14.992Z*

Hi [@Nat](/u/nat) ,

You would need to loop over your unique sample names from the previous example and get the count from the file where sample\_name = ‘SampleName’.

[![image](images/3065_001_706cb26c8083873a902ca5df36353ed053ba05ee.png)

image861×439 38.5 KB](images/3065_001_706cb26c8083873a902ca5df36353ed053ba05ee.png "image")

**Results:**  
![image](images/3065_002_e451daff2a93f5bad768032eb88be972b9333838.png)

**Note:** You need surround the variable for the current sample name with a ’ since it is a string value it needs to look for. The result of the COUNT function also needs to be named and then referenced in your File Open. In the example above, I named the result as **N** so that is the value that I read from the file.

---

## [Reply #7] Nat (@Nat)
*Posted: 2024-02-26T20:23:38.688Z*

Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton)

Thank you for the example and explanation! I followed the example you provided however, I ran into this error:

```
error; An error occurred while running Vector.  The error description is: C:\Program Files (x86)\HAMILTON\Methods\antigen_production\Post_Production_scales_v2.med(36, 1) : No value given for one or more required parameters. (0x23 - 0x2 - 0x39) ,
```

It appears that this error is inherent when using SELECT COUNT for .csv files. An alternative solution was provided but I am unsure on how to set that up.

<https://forums.pylabrobot.org/t/venus-sql-help/625/13?u=nat>

-Nat

---

## [Reply #8] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-02-26T20:55:32.168Z*

Hi [@Nat](/u/nat) ,

I was able to reproduce and correct this issue. For the counting File Open command you need to make sure to use **Open file to read**, not **Open file to append.**

[![image](images/3065_001_103aff7f2197b03c29b6b6ba3499c93a7725f69c.png)

image520×598 15.2 KB](images/3065_001_103aff7f2197b03c29b6b6ba3499c93a7725f69c.png "image")

---

## [Reply #9] Nat (@Nat)
*Posted: 2024-02-26T21:37:05.939Z*

Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton)

That is weird because the mode for the second time I open the file is already set at **Open file to read**. Building the sample\_name array from the file works fine but when it comes to opening the file for the second time is when the error occurs. I also tried with a .csv file that only contains the sample\_name column but to no luck resolving the error. Perhaps I could send you the pkg, trc, and corresponding template files?

---

## [Reply #10] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-02-26T22:11:23.255Z*

Hi [@Nat](/u/nat) ,

Here is the example method I was using to test this. The worklist should import to the same folder.

[Get Unique File Order](https://download.hamiltonsupport.com/wl/?id=zxg45u8pac6Np4MJ0HG9JfnRqXWxBcVf)  
Password: **Hamilton24**

---

## [Reply #11] Nat (@Nat)
*Posted: 2024-02-27T16:21:18.682Z*

Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton)

Thank you for the example method as I was able to take a closer look between the two methods and noticed that the error occurred due to how I concatenated my string. The single quotation marks around *t\_strSampleName* was missing, which was hard to distinguish next to the double quotation mark and tiny text ![:woman_facepalming:](https://labautomation.io/images/emoji/twitter/woman_facepalming.png?v=12 ":woman_facepalming:")

I apologize for the hassle as I’m thankful for your help! I am excited to explore more into working with spreadsheets now that I understand these principles!

---
