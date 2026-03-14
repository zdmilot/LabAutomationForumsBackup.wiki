# Convert String to Int

- **Topic URL:** https://labautomation.io/t/convert-string-to-int/547
- **Topic ID:** 547
- **Total Posts:** 6

---

## [Question #1] Stefan Golas (@Stefan)
*Posted: 2022-10-10T03:34:08.748Z*

Hi,

How do I convert a string e.g. “50” to an integer in Venus? I’m trying to use the SBS centrifuge in simulation mode by passing a string like “1200, 1400, 1200” for the array variables. I have a string tokenize function that can split the string by the commas but I don’t know how to convert from that to an int.

The trace output doesn’t register any errors but I can see that my integer arrays aren’t getting passed as input parameters.

```
2022-10-09 23:32:44> LIBRARY: Hamilton Centrifuge : Centrifuge - start;  i_strLabel = GSK_Centrifuge, i_blnCloseCoverAtEnd = 1, i_intPresentPosition = 2, i_intDirection = 0, i_intDecelleration = 1200
2022-10-09 23:32:44> LIBRARY: Hamilton Centrifuge : Centrifuge ==> _SendFirmwareCommand - progress;  i_strCommand [NodeMS], i_strParameter [zo084000zu01200]
2022-10-09 23:32:44> LIBRARY: Hamilton Centrifuge : Centrifuge ==> _SendFirmwareCommand - progress;  Command successful: er00 / No Error
2022-10-09 23:32:44> LIBRARY: Hamilton Centrifuge : Centrifuge ==> _PresentPosition ==> _SendFirmwareCommand - progress;  i_strCommand [NodeMP], i_strParameter [zp01]
2022-10-09 23:32:44> LIBRARY: Hamilton Centrifuge : Centrifuge ==> _PresentPosition ==> _SendFirmwareCommand - progress;  Command successful: er00 / No Error
2022-10-09 23:32:44> LIBRARY: Hamilton Centrifuge : Centrifuge ==> _CoverClose ==> _SendFirmwareCommand - progress;  i_strCommand [NodeMC], i_strParameter []
2022-10-09 23:32:44> LIBRARY: Hamilton Centrifuge : Centrifuge ==> _CoverClose ==> _SendFirmwareCommand - progress;  Command successful: er00 / No Error
```

EDIT: Solved, it’s in HSLAppsLib::StrConvertToNumber

---

## ~~[Reply #2] Eric Sindelar (@EricSindelar_Hamilton)~~
*Posted: 2022-10-10T14:15:38.626Z*

~~Hi Stefan,~~

~~The HSL Core library that is part of the HSL Extensions installer also includes a ConvertToInteger function. The HSL String library command StrIVal performs a similar function.~~

~~-Eric~~

---

## ~~[Reply #3] William Cunningham (@WilliamCham_Hamilton)~~
*Posted: 2022-10-10T15:19:12.413Z*

~~Hello [@Stefan](/u/stefan),~~

~~While we have multiple libraries with some of these conversions, the HSL String Library contains all of our data type conversion functions:~~

- ~~**StrAsciiToStr**: Converts ASCII integer value to a String~~
- ~~**StrFStr**: Converts a Float to a String~~
- ~~**StrFStrEx**: Converts a Float to a String with the option for language specific decimal symbol and number of significant figures~~
- ~~**StrFVal**: Converts a String to a Float~~
- ~~**StrHexIStr**: Converts an Integer into a Hexadecimal Character String~~
- ~~**StrIStr**: Converts an Integer into a String~~
- ~~**StrIVal**: Converts a String into an Integer~~
- ~~**StrStrToAscii**: Converts a String character into an ASCII integer value~~

~~As a note, VECTOR does not have CHAR or BOOL data types. CHAR are just STR and BOOL are just INT.~~

~~\~William~~

---

## [Reply #4] bdunk17 (@bdunk17)
*Posted: 2023-01-06T03:33:21.918Z*

Looks like my C++ skills might finally pay off on this project. I have a couple questions.

Does HSL offer any std equivalent libraries that provide the user dynamic/associative containers?

Does the static keyword assign a variable to a constant memory location?

---

## [Reply #5] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-01-06T21:57:01.637Z*

[@bdunk17](/u/bdunk17) - I am not 100% sure on either, so I have relayed your questions internally for further comment.

In the meantime, if you wouldn’t mind elaborating just a bit on the context or intent I may be able to provide additional info for you. Thanks.

-Nick

---

## ~~[Reply #6] Nick Healy (@NickHealy_Hamilton)~~
*Posted: 2023-01-09T18:45:45.039Z*

~~![](images/547_001_48.png) bdunk17:~~

> Does HSL offer any std equivalent libraries that provide the user dynamic/associative containers?

As far as I am aware, that type of data structure is specific to C++. HSL, while it is it’s own proprietary programming language, is most comparable to C# (though that certainly doesn’t mean they are interchangeable).

It seems that the data structure accessible through VENUS/HSL most equivalent to your query may be a dictionary, which can store an indefinite number of parameter pairs. VENUS does require that when using a dictionary, that the variant type used for the keys be conserved within the dictionary.

I use these for various purposes, via the Dictionary library of HSLExtensions (found in this [link](https://download.hamiltonsupport.com/wl/?id=x4h9EWHa4fvXuWnMSqAWYy7wWbUseHLt) from the VENUS library downloads post).

Further discussion adjacent to this topic and VENUS data structures can be found in this [post](https://forums.pylabrobot.org/t/2d-arrays/852) which may be of interest.

![](images/547_002_48.png) bdunk17:

> ~~Does the static keyword assign a variable to a constant memory location?~~

~~If you are referring to the HSL keyword used when declaring static variables, objects or functions, that actually doesn't have any bearing on their memory allocation. In HSL, 'static' dictates that the object or function will not be exported and/or visible outside of the HSL file (library) in which it is declared and used, and is essentially kept local.~~

~~When using method editor to create SMT libraries, this is the same as designating the function visibility as 'Exported', so that methods and libraries which include that library can access the function for use at the various levels the library is called.~~

~~[![image](images/547_003_e70cb52e4594b0b1d8e36e244934e2ac5e10c574_2_690x94.png)~~

~~image932×128 26.3 KB](images/547_003_e70cb52e4594b0b1d8e36e244934e2ac5e10c574_2_690x94.png "image")~~

~~In VENUS, variable memory allocation is static.~~

~~Hope this helps.~~

~~-Nick~~

---
