# Changing Color Options in Dialog Boxes

- **Topic URL:** https://labautomation.io/t/changing-color-options-in-dialog-boxes/2763
- **Topic ID:** 2763
- **Total Posts:** 10

---

## [Question #1] Devin (@djunk)
*Posted: 2024-01-12T19:38:56.799Z*

Hi all,

Does anyone know of a way to change the color options developers can choose from for elements in a dialog box? Im imagining there may be a file somewhere with hex codes that Venus uses to present the dropdown list of colors.

---

## [Reply #2] bowlineknot (@bowlineknot)
*Posted: 2024-01-12T23:08:09.606Z*

Just curious is there a particular reason you want to do this? Match dialog designs to your company colors?

---

## [Reply #3] Devin (@djunk)
*Posted: 2024-01-13T00:51:38.364Z*

Yeah this is the primary reason. Also, this would be nice to allow us to match colors used on other platforms.

---

## [Reply #4] bowlineknot (@bowlineknot)
*Posted: 2024-01-13T01:10:22.708Z*

There might be a Hamilton custom dialog template creator tool. Someone that used to work at my company created a custom dialog template that had our company logo. Makes it easy to replicate custom dialogs across methods.

---

## [Reply #5] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-01-15T16:13:55.855Z*

Hi all,

There is a tool for creating a Custom Dialog Template, which can be downloaded at this [link](https://download.hamiltonsupport.com/wl/?id=hlQvIxADUrkOpe0Vq6lBpswTxzEVfWkf). Note that it is currently incompatible with VENUS 6; I will update this thread when a compatible version is released. Instructions on how to use the Template Creator software are included in the .zip.

The software requires generation of a .xaml file from the Custom Dialog Editor, which can be exported using the Export button along the top of the window:

![image](images/2763_001_fe2d89ef77f27e4afebd1d999e4c4d4b457e58a8.png)

This .xaml file, along with an image file, is used to create a .cdt file which is stored in the Hamilton\Config folder. These .cdt files allow template selection in the first window that pops up when calling a new Custom Dialog step:

![image](images/2763_002_92f2aa13e30681ef992f0a0745715fb07659ac10.png)

Note that the Template Creator tool is not required to be able to use exported .xaml templates, as the files can be imported into new Custom Dialog commands using the Import button along the top of the Custom Dialog Editor window:

![image](images/2763_003_8d866497f728e33ef220229ffa7b17975c363145.png)

Alternatively, the Custom Dialog command can be copied/pasted directly in the Method Editor window as needed.

Thank you,  
Dan

---

## [Reply #6] LordNorm (@LordNorm)
*Posted: 2024-02-20T18:35:45.403Z*

Hi Dan, any idea when this will be available for Venus 6? We’re stuck using the Vector dialog library for our custom dialogs, which is nice but fairly limited in terms of what a user can do within one window, so we’re hoping we can get a version of the custom dialog editor in Venus 6 soon. Thanks!

---

## [Reply #7] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-02-21T14:14:07.385Z*

Hi [@LordNorm](/u/lordnorm),

There is currently no timeline for the template software compatibility updates for VENUS 6. That said, this shouldn’t stop you from using Custom Dialogs, as the instructions in my original post work in much the same way as a template does. Whether using the template software or not, a .xaml file will still need to be generated from an originally designed Custom Dialog. The difference is the template software will further create a .cdt file for choosing from the “Select a Template” window, while the raw .xaml can still be imported into a new Custom Dialog window to the same effect.

Thank you,  
Dan

---

## [Reply #8] Yolan Weiler (@weiyolan)
*Posted: 2025-03-26T15:01:00.442Z*

Hi [@DanHartman\_Hamilton](/u/danhartman_hamilton), the link seems broken now. Would you be able to re-post it ? Many thanks !

---

## [Reply #9] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-03-26T15:04:26.708Z*

Hi [@weiyolan](/u/weiyolan),

Here is an updated [link](https://download.hamiltonsupport.com/wl/?id=mT0zaHGRwDF8n3djKpG0D6SeC5inALTn) to the Custom Dialog Template Creator.

Thank you,  
Dan

---

## [Reply #10] Yolan Weiler (@weiyolan)
*Posted: 2025-03-26T15:11:44.143Z*

That was fast !! Thanks again ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=13 ":slight_smile:")

---
