# Get Labware Dimensions at Runtime

- **Topic URL:** https://labautomation.io/t/get-labware-dimensions-at-runtime/2591
- **Topic ID:** 2591
- **Total Posts:** 7

---

## [Question #1] Mason (@MasonDuran)
*Posted: 2023-12-11T17:57:34.817Z*

Hi all,

I am wondering if there is a way to get the dimensions of a labware at run time, particularly the height of a plate. I am trying to add labware at run time based on user input and I would like to get the height of a selected plate in order to determine the appropriate carrier to add it to (taller plates should go on an AC carrier where as shorter plates, ex. microtiter plates, can go on an MD carrier). I am already pulling in the .rck file, with which the labware dimensions should be associated, to use with the DevAddLabwareToTemplate function.

[![Capture](images/2591_001_04d43925f4aa344f31c6a928de74e68d9cafb3e7_2_437x500.jpeg)

Capture503×575 34.9 KB](images/2591_001_04d43925f4aa344f31c6a928de74e68d9cafb3e7_2_437x500.jpeg "Capture")

Thanks for your help!

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2023-12-11T18:37:33.147Z*

Hi [@MasonDuran](/u/masonduran) ,

If you have STAR Tools installed on your computer, you will have access to a library called Labware\_Property\_Query. There is a function in there that will return the Rack Height and Clearance Height, but will require a sequence as an input.

[![image](images/2591_001_cc62654e4e4ee9bddbad627470c8db7aebbf36a3_2_690x265.png)

image1440×554 58.8 KB](images/2591_001_cc62654e4e4ee9bddbad627470c8db7aebbf36a3_2_690x265.png "image")

---

## [Reply #3] Mason (@MasonDuran)
*Posted: 2023-12-11T18:55:16.937Z*

![](images/2591_001_1090_2.png) BrandonBare\_Hamilton:

> n in

Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton),

Is there a way to do it without requiring a sequence? Only because I would like to get the rack height prior to adding the labware to the deck and generating a sequence for it so I know where on the deck to add the labware.

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2023-12-11T19:15:34.712Z*

[@MasonDuran](/u/masonduran) ,

Yes. Same library but the **File\_GetDefinitionFileValue** function.

[![image](images/2591_001_e7046bcaaba79e55cbd7e55ef401d155d1eaca47_2_690x287.png)

image1353×564 56.6 KB](images/2591_001_e7046bcaaba79e55cbd7e55ef401d155d1eaca47_2_690x287.png "image")

The **i\_str\_ConfigFilePath** = the labware definition (full path). The **i\_str\_ValueToSearch** = “Dim.Dz”.

The function will return true or false if it doesn’t find the value and the return is a string. You will need to convert it to a float before using it. I would recommend using either the **HSLStrLib:StrFVal** function or **HSLExtensions:Core::ConvertToFloat** function to do this conversion. This should return the value from your labware defintion.

---

## [Reply #5] Mason (@MasonDuran)
*Posted: 2023-12-11T20:48:46.573Z*

[@BrandonBare\_Hamilton](/u/brandonbare_hamilton) ,

Perfect, that worked! Is there any documentation that lists the different **i\_str\_ValueToSearch** for each labware definition value in case I want to get some other value (ex. plate format, stack height etc)?

Thanks for providing this info

---

## [Reply #6] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2023-12-11T20:53:55.137Z*

Hi [@MasonDuran](/u/masonduran) ,

There is an excel file that lists the keys that can be queried using that function within the Labware Properties folder.

![image](images/2591_001_87f4078a0fbe762ff34a22a5fee99135750185d2.png)

---

## [Reply #7] Mason (@MasonDuran)
*Posted: 2023-12-11T21:10:27.227Z*

[@BrandonBare\_Hamilton](/u/brandonbare_hamilton) Great, thanks again!

---
