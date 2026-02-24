# Calculate time elpased

- **Topic URL:** https://labautomation.io/t/calculate-time-elpased/2737
- **Topic ID:** 2737
- **Total Posts:** 15

---

## [Question #1] Starrif2263 (@Starrif2263)
*Posted: 2024-01-10T02:27:15.343Z*

Hello community,

Is there a simple library for calculating the time elapsed between two time format string?  
I have a date string on a barcode and i would like to check if the barcode has expired, older than 7 days, by comparing today’s date with the date on the barcode.  
Thanks in advance

---

## [Reply #2] Huajiang Wei (@Huajiang)
*Posted: 2024-01-10T05:02:33.261Z*

for there is no variable type for date in hsl, there is no simple calculation like in other language, you have to write these calculation in hsl or write COM to extend function of hsl.

I write the hsl script to do the calculation

```
function DaysInMonth(variable y, variable m) variable
{
   if(m==1 || m==3 || m==5 || m==7 || m==8 || m==10 || m==12) return(31);
   if(m==2){
      if(y%4==0 && y%100!=0) return (29);
      if(y%400==0) return (29);
      return (28);
   }
   return (30);
}
function CompareDate(variable y, variable m, variable d, variable y1, variable m1, variable d1) variable{
   if(y>y1) return(1);   if(y<y1) return(-1);
   if(m>m1) return(1);   if(m<m1) return(-1);
   if(d>d1) return(1);   if(d<d1) return(-1);
   return(0);
}
function DasyBetween(string d1, string d2) variable{
   variable days(0);
   variable cp(0);
   variable y,m,d,cy,cm,cd,i,j;
   y=IVal(d1.Mid(0,4));
   m=IVal(d1.Mid(4,2));
   d=IVal(d1.Mid(6,2));
   cy=IVal(d2.Mid(0,4));
   cm=IVal(d2.Mid(4,2));
   cd=IVal(d2.Mid(6,2));
   cp=CompareDate(y,m,d, cy, cm, cd);
   if(cp==0) return (0);
   if(cp<0){
      for(i=y;i<=cy;i++){
         for(j=1;j<=12;j++){
            if((i==y && j<m) || (i==cy && j>cm)) days=days+0;
            else if(i==y && j==m && i==cy && j==cm) days=days+cd-d;
            else if(i==y && j==m) days=days+DaysInMonth(i,j)-d;
            else if(i==cy && j==cm) days=days+cd;
            else days=days+DaysInMonth(i,j);
         }
      }
      return(days);
   }
   else{
      for(i=cy;i<=y;i++){
         for(j=1;j<=12;j++){
            if((i==cy && j<cm) || (i==y && j>m)) days=days+0;
            else if(i==cy && j==cm && i==y && j==m) days=days+d-cd;
            else if(i==cy && j==cm) days=days+DaysInMonth(i,j)-cd;
            else if(i==y && j==m) days=days+d;
            else days=days+DaysInMonth(i,j);
         }
      }
      return(-days);
   }
}
method main()
{
   string barcode("20230105");
   variable days(0);
   string date("");
   date=GetDate("%Y%m%d");
   Trace(DasyBetween(barcode, date));
   Trace(DasyBetween(date, barcode));
   return;
}
```

---

## [Reply #3] Lianbiao Cheng (@colobe)
*Posted: 2024-01-10T08:14:28.482Z*

![](images/2737_001_1315_2.png) Huajiang:

> `date=GetDate("%Y%m%d");`

```
#ifndef __HSL_ExpirationTimeCalc_hsl__
#define __HSL_ExpirationTimeCalc_hsl__	1

namespace ExpirationTimeCalc
{
function DaysInMonth(variable y, variable m) variable
{
   if(m==1 || m==3 || m==5 || m==7 || m==8 || m==10 || m==12) return(31);
   if(m==2){
      if(y%4==0 && y%100!=0) return (29);
      if(y%400==0) return (29);
      return (28);
   }
   return (30);
}
function CompareDate(variable y, variable m, variable d, variable y1, variable m1, variable d1) variable{
   if(y>y1) return(1);   if(y<y1) return(-1);
   if(m>m1) return(1);   if(m<m1) return(-1);
   if(d>d1) return(1);   if(d<d1) return(-1);
   return(0);
}
function DasyBetween(string d1, string d2) variable{
   variable days(0);
   variable cp(0);
   variable y,m,d,cy,cm,cd,i,j;
   y=IVal(d1.Mid(0,4));
   m=IVal(d1.Mid(4,2));
   d=IVal(d1.Mid(6,2));
   cy=IVal(d2.Mid(0,4));
   cm=IVal(d2.Mid(4,2));
   cd=IVal(d2.Mid(6,2));
   cp=CompareDate(y,m,d, cy, cm, cd);
   if(cp==0) return (0);
   if(cp<0){
      for(i=y;i<=cy;i++){
         for(j=1;j<=12;j++){
            if((i==y && j<m) || (i==cy && j>cm)) days=days+0;
            else if(i==y && j==m && i==cy && j==cm) days=days+cd-d;
            else if(i==y && j==m) days=days+DaysInMonth(i,j)-d;
            else if(i==cy && j==cm) days=days+cd;
            else days=days+DaysInMonth(i,j);
         }
      }
      return(days);
   }
   else{
      for(i=cy;i<=y;i++){
         for(j=1;j<=12;j++){
            if((i==cy && j<cm) || (i==y && j>m)) days=days+0;
            else if(i==cy && j==cm && i==y && j==m) days=days+d-cd;
            else if(i==cy && j==cm) days=days+DaysInMonth(i,j)-cd;
            else if(i==y && j==m) days=days+d;
            else days=days+DaysInMonth(i,j);
         }
      }
      return(-days);
   }
}

}
#endif
```

You can bulit a library HSL. Then at method import this library. And use direct.

[![1](images/2737_002_144e2e755dab7d6239b623bbaf406bfa75d60748_2_690x228.png)

11213×402 36.5 KB](images/2737_002_144e2e755dab7d6239b623bbaf406bfa75d60748_2_690x228.png "1")

  
![2](images/2737_003_c6d1e934ad30accf7bdfb3988ad54d313bcce5d9.png)

---

## [Reply #4] Starrif2263 (@Starrif2263)
*Posted: 2024-01-10T16:45:05.043Z*

[@Huajiang](/u/huajiang) and [@colobe](/u/colobe),  
Thanks you very much for the suggestions. This is really an elegant way to tackle that problem. I am going to give it a try.

---

## [Reply #5] Huajiang Wei (@Huajiang)
*Posted: 2024-01-11T03:25:31.367Z*

make following modifications, these useless functions can be hide.

```
#ifndef __HSL_ExpirationTimeCalc_hsl__
#define __HSL_ExpirationTimeCalc_hsl__	1

namespace ExpirationTimeCalc
{
   #ifndef HSL_RUNTIME
      function DasyBetween(string d1, string d2) variable;
   #endif
   #ifdef HSL_RUNTIME
      function DaysInMonth(variable y, variable m) variable
      {
         if(m==1 || m==3 || m==5 || m==7 || m==8 || m==10 || m==12) return(31);
         if(m==2){
            if(y%4==0 && y%100!=0) return (29);
            if(y%400==0) return (29);
            return (28);
         }
         return (30);
      }
      function CompareDate(variable y, variable m, variable d, variable y1, variable m1, variable d1) variable{
         if(y>y1) return(1);   if(y<y1) return(-1);
         if(m>m1) return(1);   if(m<m1) return(-1);
         if(d>d1) return(1);   if(d<d1) return(-1);
         return(0);
      }
      function DasyBetween(string d1, string d2) variable{
         variable days(0);
         variable cp(0);
         variable y,m,d,cy,cm,cd,i,j;
         y=IVal(d1.Mid(0,4));
         m=IVal(d1.Mid(4,2));
         d=IVal(d1.Mid(6,2));
         cy=IVal(d2.Mid(0,4));
         cm=IVal(d2.Mid(4,2));
         cd=IVal(d2.Mid(6,2));
         cp=CompareDate(y,m,d, cy, cm, cd);
         if(cp==0) return (0);
         if(cp<0){
            for(i=y;i<=cy;i++){
               for(j=1;j<=12;j++){
                  if((i==y && j<m) || (i==cy && j>cm)) days=days+0;
                  else if(i==y && j==m && i==cy && j==cm) days=days+cd-d;
                  else if(i==y && j==m) days=days+DaysInMonth(i,j)-d;
                  else if(i==cy && j==cm) days=days+cd;
                  else days=days+DaysInMonth(i,j);
               }
            }
            return(days);
         }
         else{
            for(i=cy;i<=y;i++){
               for(j=1;j<=12;j++){
                  if((i==cy && j<cm) || (i==y && j>m)) days=days+0;
                  else if(i==cy && j==cm && i==y && j==m) days=days+d-cd;
                  else if(i==cy && j==cm) days=days+DaysInMonth(i,j)-cd;
                  else if(i==y && j==m) days=days+d;
                  else days=days+DaysInMonth(i,j);
               }
            }
            return(-days);
         }
      }
   #endif
}
#endif
```

hsl is too old, and it lacks too many features of modern programming languages. If we do it in C#, two line code is enough.

```
    string barcode = "20240105";
    var offset = (DateTime.Now - new DateTime(int.Parse(barcode.Substring(0,4)), 
        int.Parse(barcode.Substring(4,2)), 
        int.Parse(barcode.Substring(6,2)))).Days;
```

---

## [Reply #6] Starrif2263 (@Starrif2263)
*Posted: 2024-01-11T17:48:08.178Z*

Thank providing the additional information. I was also able to hide the helper functions by just using the keyword private in front of the function. It achieves the same results as using HLS\_RUNTIME declarations.  
I agree with you that this much easier in other languages.  
Robust testing is really needed for these function, I will try to create a function for better error handling. I noticed that if the value in d1 is not correct, let say a mislabeled barcode that contains a letter or missing characters, the function return still something. I will circle back once I have something robust.  
Thanks again for the head start.

---

## [Reply #7] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-01-11T20:22:14.858Z*

Hi [@Starrif2263](/u/starrif2263),

Another option is to use the HSLTime Library, which can be downloaded at this [link](https://download.hamiltonsupport.com/wl/?id=TppwQ8B0p29LxHxBGEHqXhH4HgyNR2K3). The list of commands can be seen in the image below:

![image](images/2737_001_cb17ecd3fc9ac4f480f1fbe64394f8c297e56ce8.png)

Using the ‘GetTimeSpan’ command will allow input of a start time, end time, and unit (i.e. ‘days’), then will output a float of the difference between the input times. For example, the command in the image below would return a ‘7’ for the ‘l\_fltTimeSpan’ variable:

![image](images/2737_002_3d9c35b4946fe2b7b86c541663d8a25c2b92f4f3.png)

The other functions are useful for formatting or retrieving times as strings.

Thank you,  
Dan

---

## [Reply #8] Starrif2263 (@Starrif2263)
*Posted: 2024-01-11T22:23:57.941Z*

[@DanHartman\_Hamilton](/u/danhartman_hamilton),

I was pretty sure Hamilton had a library for this. It was fun though working with [@Huajiang](/u/huajiang) codes and creating the error handling for these function library.  
Thank again for sharing [@DanHartman\_Hamilton](/u/danhartman_hamilton).

---

## [Reply #9] Starrif2263 (@Starrif2263)
*Posted: 2024-01-12T01:17:46.718Z*

Update: [@DanHartman\_Hamilton](/u/danhartman_hamilton), the HSTime library does not really work for what [@Huajiang](/u/huajiang) and I were talking about. It seems to require a string in a certain format (with / or - between ). For what we were talking about the time is part of the barcode string without those characters (ei 2024011 not 2024/01/11). The snippet of codes from [@Huajiang](/u/huajiang) are more like what I was talking about for this problem.  
Thanks again.

---

## [Reply #10] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-01-12T02:23:43.295Z*

[@Starrif2263](/u/starrif2263) ,

One more suggestion using the HSLTime library. As long as the barcode follows a consistent format, which appears to be the case, it is easy to convert the barcode into the date format that the library is looking for. See below:

![Timespan Logic](images/2737_001_2502b825df1bea13eb59dc897136f6b160edc0ea.png)

![image](images/2737_002_35b29f9cda5d36e35c5b16de3e4f404f7ec0590f.png)

![Trace of results](images/2737_003_8b37473db8ca4ae99f42b52b21075676212506b9.png)

---

## [Reply #11] Starrif2263 (@Starrif2263)
*Posted: 2024-01-12T13:44:56.808Z*

Thank you [@BrandonBare\_Hamilton](/u/brandonbare_hamilton),  
Immediately after I sent the response I told myself the same thing, i could rebuild the string such that it is compatible with the library. It’s always good to have options. I would admit that the way your approach, takes care of the error handling i was trying to address.

Cheers.

---

## [Reply #12] Erik (@EH421)
*Posted: 2024-04-03T16:40:31.354Z*

I’m trying to use the GetTimespan functionality from the example above. I downloaded and installed the library using the installer and added it to my method. When I try to run the GetTimespan function, I see the start and end dates in the trace but then I get an “class not registered” error. Any idea why this isn’t working?

![image](images/2737_001_016f21fe35bb24633af5445f412b711f496944a6.png)

I’m also noticing that I get the same error with the included library demo methods.

---

## [Reply #13] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-04-03T17:21:55.004Z*

Hi [@EH421](/u/eh421),

The error you’re receiving usually occurs due to an incomplete install of the library. For the HSLTime library to work, it requires the following files to exist in the HAMILTON\Bin folder:

![image](images/2737_001_32f393a6abc66e2a8d046c2b666c66f48a83e062.png)

Additionally, these files need to be registered in order to work. For both of these to occur, the user account used to run the installer will need to have sufficient administrator privileges and modification access for the HAMILTON folder. I suggest checking the HAMILTON folder Security properties to ensure your user account has full control (see below) and that the account also has administrator rights (best to run the .exe by right-clicking on it and selecting “Run as administator”). In some cases, IT will be required to allow appropriate access.

![image](images/2737_002_69e68b9baa6ad19b18eff27831fa4ff77695c249.png)

![image](images/2737_003_e4a5ab1f3247c836ae9cbc59e638419ea7d856af.png)

Thank you,  
Dan

---

## [Reply #14] Erik (@EH421)
*Posted: 2024-04-03T17:27:29.894Z*

Thank you. It looks like it installed all the files but did not place the .tlb and .dll files in the bin folder. I manually transferred them and they worked. This is what my folder structure looked like after running the installer as admin. I’m working under the assumption that those two files should’ve been installed in the bin folder but were not. Can you also tell me what the unins000.dat and .exe files are for?

![image](images/2737_001_8c4d768087d7b78ba4a3803cd106f690060bc723.png)

---

## [Reply #15] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-04-03T17:32:28.757Z*

Hi [@EH421](/u/eh421),

The unins000.dat and .exe files are used to properly uninstall software. They get placed in their respective folders during the install process. They can be ignored, as deleting them can cause software to not uninstall correctly in the future leaving behind unnecessary files. To note, I have three pairs of these files in my Bin folder for separate libraries, and confirm which library each is for by opening the .dat file in a text editor.

Thank you,  
Dan

---
