# Remove ML_STAR from smt

- **Topic URL:** https://labautomation.io/t/remove-ml-star-from-smt/5790
- **Topic ID:** 5790
- **Total Posts:** 4

---

## [Question #1] Duane Currier (@DCurrier)
*Posted: 2025-03-28T17:15:50.005Z*

Is it possible to remove the ML\_STAR device from an smt library? I want to set up a sub-method that takes the ML\_STAR device as an argument. I copied and pasted some steps that referenced the device and Method Editor added the ML\_STAR device to the toolbox tree. Even after reconfiguring the steps to use an argument, I don’t see any way to remove the device from the library.

The smt is not very big, so I could start over, but if I end up in this situation in the future with a larger smt, I’ll be more grumpy about rebuilding from scratch.

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-03-28T19:03:21.709Z*

Hi [@DCurrier](/u/dcurrier) ,

Does your SMT function have a reference to ML\_STAR (Instrument Microlab Star)?  

[![image](images/5790_001_1ed845439d19c68f3bc723d6363945b8ef68a963_2_690x218.png)

image1460×463 50.9 KB](images/5790_001_1ed845439d19c68f3bc723d6363945b8ef68a963_2_690x218.png "image")

  

[![image](images/5790_002_d7bab9892876512a7cbff379db530de2b87c2ffb.png)

image180×198 3.75 KB](images/5790_002_d7bab9892876512a7cbff379db530de2b87c2ffb.png "image")

When this is referenced, then that function in the SMT will display the ML\_STAR (name can be whatever you name it) toolbox that contains aspirate, dispense, etc. The ML\_STAR device is tied to the ML\_STAR functions.

To remove it, you need to edit the function parameters and remove the ML\_STAR device reference.

[![image](images/5790_003_74817679147b64066d8a54e001ca859ec6214020.png)

image840×119 4.94 KB](images/5790_003_74817679147b64066d8a54e001ca859ec6214020.png "image")

Another option that can be used is to reference **Any Instrument** as the type. This will accept any device level object (ML\_STAR, TrackGripper, Nimbus, etc) but will not add the ML\_STAR Toolbox functions.

[![image](images/5790_004_54de3cfca5ea9980cc78012dc6af463d11192285_2_690x224.png)

image1397×454 19 KB](images/5790_004_54de3cfca5ea9980cc78012dc6af463d11192285_2_690x224.png "image")

---

## [Reply #3] Duane Currier (@DCurrier)
*Posted: 2025-03-28T19:29:47.958Z*

Thanks [@BrandonBare\_Hamilton](/u/brandonbare_hamilton)!

My function did reference ML\_STAR as a parameter which was set to Instrument Microlab STAR. Changing it to Any Instrument does remove ML\_STAR from the toolbox, and maintains the ML\_STAR parameter within the function. This is what I was looking for.

Is this the preferred way to reference an instrument in an smt that will be used on instruments with different configurations? I don’t need the pipetting steps; I just need an instrument to pass into steps like Venus::GetNumberOfChannels.

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-03-28T20:21:25.411Z*

Hi [@DCurrier](/u/dcurrier) ,

Its personal preference. The ML\_STAR option filters any other device that is associated with the Method or Layout, so it prevents the user from accidentally selecting a device that is not compatible with the functions internal to the SMT. It is more an issue for Vantage installs where EntryExit and TrackGripper devices are more common and would not work with the function you listed. But if the only device on your system is the ML\_STAR device, then you do not have any worry here.

**Note:** When I refer to device on the system, I am referring to a device level object. As in a device that must be added to the System tab of the deck layout. Most devices that we integrate with do not have this requirement and would not affect this parameter.

---
