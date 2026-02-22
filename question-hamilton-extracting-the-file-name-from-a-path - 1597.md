# [Question] Hamilton Extracting the file name from a Path

- **Topic URL:** https://labautomation.io/t/question-hamilton-extracting-the-file-name-from-a-path/1597
- **Topic ID:** 1597
- **Total Posts:** 3

---

## [Question #1] Gellator (@Gellator)
*Posted: 2023-05-30T19:51:18.357Z*

I’m currently working on a method that queries a .CSV file that holds a multitude of different plate information. I wanted to use SQL commands to filter through this information to extract certain plates. However, for .CSV file SQL commands you need the file name. While many other examples do this they explicitly type out the name of the file.

For this use case the file path and name of the file need to be dynamic not explicit. TO that end I was wondering if there was a nice way of extracting the file name from the path. While I have seen the fillLib can find the Path given a directory and file name I was wondering if there is a similar library that can return the filename given a path.  

[![image](images/1597_001_0a6d301325fbf25646385bef637ac71520a3777c_2_474x500.png)

image547×577 61.9 KB](images/1597_001_0a6d301325fbf25646385bef637ac71520a3777c_2_474x500.png "image")

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-05-30T20:22:30.789Z*

Hi [@Gellator](/u/gellator),

Your best option for this is our HSLExtensions library, for which the installer can be downloaded at this [link](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FHSLExtensions.Setup_v1.1.0.zip&mode=grid&download=1). This actually installs several libraries to the “HAMILTON\Library\HSLExtensions” folder. The one of interest to you will be the ‘File’ library, which has the following commands:

![image](images/1597_001_8a6eb6410b90d2685043d7998b06414e9f898fe4.png)

I suggest looking through some of the other libraries that are installed as well, since they contain many useful commands. I regularly use the String, File, Directory, Array, and Sequence libraries.

Let me know if you have any questions.

Thank you,  
Dan

---

## [Reply #3] Luke Witt (@LukeWitt)
*Posted: 2023-05-30T20:53:34.022Z*

The File Extensions Library is going be the quickest, but i’ve also used the String library if you need to do this without any additional libraries:

[![image](images/1597_001_a19bb73ff63e7969aaef60b0b1b6a002bdd1a540_2_690x328.png)

image1280×610 179 KB](images/1597_001_a19bb73ff63e7969aaef60b0b1b6a002bdd1a540_2_690x328.png "image")

---
