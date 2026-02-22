# SetLiquidClass parameter definition

- **Topic URL:** https://labautomation.io/t/setliquidclass-parameter-definition/4204
- **Topic ID:** 4204
- **Total Posts:** 16

---

## [Question #1] colin wehrhan (@cwehrhan)
*Posted: 2024-07-30T23:53:05.399Z*

Hi,

I was wondering where I can find the parameters and values for LiquidClassLib::SetLiquidClassAspirateParameter

[![image](images/4204_001_44d12c66d52aba079eee85bfd3547de2e2ecedbb_2_690x390.png)

image2105×1190 131 KB](images/4204_001_44d12c66d52aba079eee85bfd3547de2e2ecedbb_2_690x390.png "image")

Looking to test a lot of mixing and set the mixing speed on the fly! Is there a dictionary somewhere?

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-07-31T00:57:55.918Z*

Hi [@cwehrhan](/u/cwehrhan) ,

I would suggest installing this version of the [Liquid Class Library](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FLiquid%20Class%20Library%2FInstall%20LiquidClassLibrary%20V1.1.1.exe&mode=grid&download=1). It is a lot easier to work with and the parameters are not as generic.

Get/Set all parameters at one time…  

[![image](images/4204_001_55e6c07fd312286d32236176f794fe01edd0040b.png)

image818×398 15.7 KB](images/4204_001_55e6c07fd312286d32236176f794fe01edd0040b.png "image")

Or individual settings for a single liquid class…  
![image](images/4204_002_f4f892245b157e54b7d66fd1664784c61a69e185.png)

---

## [Reply #3] Roooo (@Roooo)
*Posted: 2024-07-31T07:59:00.344Z*

Not sure if my version is the same as yours, but for me the library defined constant variables for the various parameters  
![image](images/4204_001_260d2286b77219058a4b6e8081c37822e4341f32.png)

---

## [Reply #4] colin wehrhan (@cwehrhan)
*Posted: 2024-08-02T17:00:29.392Z*

Lol I didn’t even look in the drop down.

Going to use Brandon’s solution, as it is easier to work with!

---

## [Reply #5] cbcbcbc (@cbcbcbc)
*Posted: 2024-08-06T14:53:56.461Z*

Is there a copy of this library that will work with Venus 4.5? [@BrandonBare\_Hamilton](/u/brandonbare_hamilton)

---

## [Reply #6] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-08-07T23:02:47.060Z*

[@cbcbcbc](/u/cbcbcbc) ,

The Liquid Class Library is compatible with VENUS 4. I actually installed it on a VENUS 4 computer today.

---

## [Reply #7] cbcbcbc (@cbcbcbc)
*Posted: 2024-08-08T12:41:45.652Z*

[@BrandonBare\_Hamilton](/u/brandonbare_hamilton) I tried installing on a VM and am getting this message as it’s importing liquid classes. It looks like the libraries installed, though. Anything special in these liquid classes that I’m missing?  

[![image](images/4204_001_227ab669c40fdb28de127996b3c5760ef51ac713_2_690x327.png)

image708×336 61.1 KB](images/4204_001_227ab669c40fdb28de127996b3c5760ef51ac713_2_690x327.png "image")

---

## [Reply #8] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-08-08T19:19:20.848Z*

Did you select the check box to install the LiquidClassLibraryWhiPip? If so, that is likely your problem.

![image](images/4204_001_a2636de3d3a2d4f7ffeed149adf63f38ca08148c.png)

WhipPip is used only by MagPip channels which require a Vantage Venus 6 install. For your installation, you would need to keep that unchecked.

---

## [Reply #9] cbcbcbc (@cbcbcbc)
*Posted: 2024-08-08T20:19:39.085Z*

That I did. Thanks!

---

## [Reply #10] Martin (@Martin)
*Posted: 2024-11-13T13:30:24.998Z*

Is it possible that there is a delay until the Liquid Class is actually manipulated by the SetLiquidClassXxxxParameters functions? I wrote a method that adapts the liquid class parameters and immediately performs pipetting 10 times. It looks like the first transfer always uses the previous conditions. Any suggestions?

---

## [Reply #11] Sorro (@Sorro)
*Posted: 2024-11-13T13:43:28.587Z*

Hey Martin,  
you could insert a pause timer to grant the liquid class database some seconds to update and check if this resolves your issue.  
I can totally imagine that updating the database takes some seconds to save and become active.

---

## [Reply #12] Martin (@Martin)
*Posted: 2024-11-13T14:22:06.938Z*

I will try that, but it might be challenging to wait “some” seconds. What if sometimes the changes applied and some other times not? Is there something like “WaitForTadmUpload” or is it even possible to use exactly this function?

---

## [Reply #13] Martin (@Martin)
*Posted: 2024-11-13T16:15:00.981Z*

In simulation mode, liquid class parameters are stored immediately. At least, using “GetLiquidClassParameters\_XXXX” immediately after adapting the liquid class results in the new value.

I will test soon in physical mode using extreme aspiration / dispensation flow rates.

---

## [Reply #14] Gareth Price (@Gareth)
*Posted: 2024-11-13T16:33:22.596Z*

Maybe make an infinite loop and keep checking the parameters with `GetLiquidClassParameters` as you described and break the loop when the parameter is set to what you set it to?

---

## [Reply #15] Martin (@Martin)
*Posted: 2024-11-14T06:00:23.459Z*

thats what I did in simulation mode, but using `GetLiquidClassParameters` instantly returned the new values. Not sure, if there could be a difference in physical mode, so I will test.

---

## [Reply #16] Sorro (@Sorro)
*Posted: 2024-11-14T06:00:41.367Z*

This is a fair point. I didn’t think of different lag times.  
But [@Gareth](/u/gareth) has a neat solution for that, I think.

---
