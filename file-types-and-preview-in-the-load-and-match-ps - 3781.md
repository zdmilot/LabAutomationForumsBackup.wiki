# File types and preview in the Load and Match PS

- **Topic URL:** https://labautomation.io/t/file-types-and-preview-in-the-load-and-match-ps/3781
- **Topic ID:** 3781
- **Total Posts:** 10

---

## [Question #1] NFred (@NFred)
*Posted: 2024-06-06T08:52:42.748Z*

So I am having problems with the Load and Match-power step. The Programmer’s Manual’s version of this step seems to be outdated, at least the screenshots look different?

Anyhooow, does it matter where the source file for the step is situated? I can’t get the preview to show no matter where I put the file, and I have also tried different formats (.csv,.xlsx and .xls). Where does Venus pick the “sheet:” -file name from and what does it even allude to? Now it just gives me the same file name as a default that it picked from some earlier try?

I must admit that I am getting close to the point of thinking “Why, God, why can’t any of this be just a little more intuitive?”… which is maybe a discussion for another thread ![:smiling_face_with_tear:](https://labautomation.io/images/emoji/twitter/smiling_face_with_tear.png?v=12 ":smiling_face_with_tear:")

Thanks!

---

## [Reply #2] NFred (@NFred)
*Posted: 2024-06-07T05:44:47.435Z*

Ah, I accidentally deleted the post ![:neutral_face:](https://labautomation.io/images/emoji/twitter/neutral_face.png?v=12 ":neutral_face:")  
Well now it’s back.

---

## [Reply #3] NFred (@NFred)
*Posted: 2024-06-07T09:31:36.299Z*

And overall I have suddenly lost file-reading functionality that still worked ok yesterday. I even re-installed Venus but it didn’t help. Like loops that iterate over a file, the script doesn’t even enter those loops anymore, and as a result the arrays inside the loop don’t get populated. This is mysterious.

---

## [Reply #4] NFred (@NFred)
*Posted: 2024-06-07T10:30:17.270Z*

[![snip1](images/3781_001_a6cf24f33d1b923820ed6fb15324bc11595a544f_2_690x345.png)

snip1995×498 39.3 KB](images/3781_001_a6cf24f33d1b923820ed6fb15324bc11595a544f_2_690x345.png "snip1")

  

[![snip2](images/3781_002_74db5b6fb3c8881d4a91cb1b38fc6c2ba6f8b35a_2_690x159.png)

snip21562×362 99.3 KB](images/3781_002_74db5b6fb3c8881d4a91cb1b38fc6c2ba6f8b35a_2_690x159.png "snip2")

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-06-07T13:23:56.146Z*

Can you please provide a copy of the file you’re using so we can help troubleshoot? You can upload it [here](https://download.hamiltonsupport.com/wl/?id=ztUaBHqQBnYresCYx5l1CG5rosE3ToFQ). Password is: Hamilton23

The sheet name refers to the sheets in the \*.xls or \*.xlsx workbook file. Your file could contain Sheet1, Sheet2, etc. so it needs to be specified. Also, ensure that the sheet name ends in a $ to open the entire sheet as detailed in the html help for the File: Open step - see excerpt below.

[![image](images/3781_001_41b8a52f54a71083eaa6dfee17688bd68d8622dc.png)

image965×118 2.96 KB](images/3781_001_41b8a52f54a71083eaa6dfee17688bd68d8622dc.png "image")

---

## [Reply #6] NFred (@NFred)
*Posted: 2024-06-10T05:46:14.611Z*

Hi and thanks for your reply [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton)

I added the $-sign but that didn’t seem to solve it. The files are now uploaded under the link you provided.

---

## [Reply #7] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-06-10T13:07:59.898Z*

Sorry, I should have provided more clarification - can you provide the worklist input file you’re trying to use?

Does the workbook include a sheet name of inputfile that is set in your File:Open command? This name should correspond to the sheets in the workbook such as below:

![image](images/3781_001_cc953544083b038c423342b16b8eaa7de08b82c2.png)

To read from Sheet1 you would put “Sheet1$” in the Sheet name parameter input:

![image](images/3781_002_65ba6fb93c1ab1e5e2880f3c3ef103f68e90bd67.png)

---

## [Reply #8] NFred (@NFred)
*Posted: 2024-06-11T06:00:04.503Z*

Now it works. Thanks so much, Eric! I don’t know why it got so complicated for my brain ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

An additional question: I still can’t understand why I can get the file preview at times and most often not? What affects this functionality? I suspect it has something to do with the way the input files are formatted, and possibly with the fact that I am forced to transfer files between iOS and Windows.

Another question: what is the way to tell Venus to look for the Header Row of the input file from some other place than the first row?

Thanks again!

---

## [Reply #9] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-06-11T14:05:40.017Z*

I haven’t run into issues before with the file preview, but I have exclusively worked with Windows setups. It does require that you have a link to the specific file for the initial setup (not a variable input) and if the workbook contains multiple sheets, then the preview will initially be blank, so you have to select the specified sheet from the drop-down to get the preview.

![image](images/3781_001_f53fed5324ee4e29a3ad9899610791eea0ce254e.png)

If you could provide some example files that you had issues with, we could look into it further.

As for the header, you have some options to use the File: Set Position function to skip over rows before starting to read the file. You can also treat it as a file with no headers and specify each column as 1, 2, 3, etc. More information can be found in the html help for the File: Open command.

![image](images/3781_002_064b62b9434940cc31fd54ab39634d36003713cb.png)

---

## [Reply #10] NFred (@NFred)
*Posted: 2024-06-12T05:51:48.255Z*

Thanks again. After all this I actually got my first full normalization from file- protocol working, complete with a barcode check so I am feeling like I can do anything ![:grin:](https://labautomation.io/images/emoji/twitter/grin.png?v=12 ":grin:")

---
