# Error When Trying to Open Methods

- **Topic URL:** https://labautomation.io/t/error-when-trying-to-open-methods/3097
- **Topic ID:** 3097
- **Total Posts:** 18

---

## [Question #1] Jackson (@HamiltonUser)
*Posted: 2024-02-29T21:10:23.005Z*

Hey everyone,

The PC attached to our Hamilton STAR stopped working last week and our IT team was able to get a new PC up and running which was backed up with everything from the old hard drive.

I have no issues opening the Hamilton Method Editor, but when I try to open any method I get an error that says “Class not registered” and I’m not really sure what that means. Does anyone know what this error is or how to resolve it? Thanks!

![image](images/3097_001_ebba0e306899adbf7dc96b66ec99a8c0c592b54c.png)

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-02-29T21:52:46.093Z*

Hi [@HamiltonUser](/u/hamiltonuser) ,

It appears that your IT simply copied all the files/directories from the hard drive to the new PC, however that means none of the programs were properly installed. The good news is your methods are preserved, but you will need to run the VENUS installation to register all the relevant files. Afterwards it should work again.

**Note:** If the new PC is Windows 11 that will require VENUS 6 which also would require firmware upgrades on your STAR if you were running < VENUS 5.

---

## [Reply #3] Gareth Price (@Gareth)
*Posted: 2024-03-01T12:10:15.256Z*

Also remember to run any installers for the libraries that you use!

---

## [Reply #4] Jackson (@HamiltonUser)
*Posted: 2024-03-01T15:39:30.619Z*

Gotcha. Thanks! We had VENUS 6 installed on the previous PC so our STAR should have all of the firmware upgrades.

---

## [Reply #5] Daniel Leach (@Optimize)
*Posted: 2024-03-11T13:56:43.066Z*

I had a similar issue after Venus re-install

![image](images/3097_001_99fa4d4a7d2fa7c4999f4b6545e109079a0775c7.png)

any advice ?

---

## [Reply #6] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-03-11T18:44:01.862Z*

Hi [@Optimize](/u/optimize) ,

That error happened because the Liquid Class editor failed to be registered. This usually happens when group policies deny registry access to the installer or a Firewall interferes. Unfortunately, you will have to uninstall Venus 4 and SQL server to try again since your install made it partly through. You need to ensure you have full admin access and run the installer as admin to ensure proper installation.

Follow the instructions in this post below to ensure full un-install.  
<https://forums.pylabrobot.org/t/venus-4-reinstallation-error-win-10/3111/7?u=brandonbare_hamilton>

---

## [Reply #7] Jackson (@HamiltonUser)
*Posted: 2024-03-15T15:13:15.287Z*

Okay - we got the “class not registered” error sorted with re-installation and are now seeing other errors. One seems to be related to invalid file names, this appears for multiple things including what’s pictured below (core grip tool location). Is this happening because the re-installation was not completely successful, or is this because not all files were copied to the new PC from the old PC? Thanks for all of your help so far Brandon!

![image](images/3097_001_5105b0a37b2251e070e0c8ee67fe51c6ea8e739e.png)

![image](images/3097_002_49e306e4386fa05fe427fe9607a06096e5858873.png)

---

## [Reply #8] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-03-15T16:20:21.527Z*

Hi [@HamiltonUser](/u/hamiltonuser),

Those missing files are optional files that are selected during the standard installation process. The window pops at the end after the Desktop is populated with the VENUS shortcuts. The files are optional, but are commonly used default files so typically all Libraries and Labware (not including Old Labware) are selected to install along with the rest of the software.

The files can be selected for installation after the install is complete by opening Method Editor, going to the Tools menu, and selecting “Hamilton Support Software…”

![image](images/3097_001_66fa92ae165b576bdedaca65cb2d95c26be503c7.png)

After a few moments, a new window will pop up that has a tree of items to select from. I suggest selecting all of the Libraries and Labware items by unchecking then checking the parent branch for each (note, VENUS 6 automatically selects a subset of the HSL Libraries):

![image](images/3097_002_a98c3dd4667c2105731bc28226aa6fe1d94906e2.png)

You’ll notice in this list are the two items missing from your post: Labware State under Libraries, and CO-RE Grip under Labware.

Thank you,  
Dan

---

## [Reply #9] Jackson (@HamiltonUser)
*Posted: 2024-03-15T18:57:58.840Z*

Dan - this was great. Thank you!

That resolved most of the issues, but there’s one error message that’s still popping up. Its the tip carrier that we use, TIP\_CAR\_480\_STF\_A00. I unchecked/checked “Labware” in the support software which is what I assume this carrier would be under. Any thoughts why this isn’t popping up in the labware broswer/on our deck after doing the above fix?

![image](images/3097_001_2794f3ed757a04bb68689e8eb4b94a0cb7169db6.png)

---

## [Reply #10] John (@Kastronaut)
*Posted: 2024-03-15T19:02:49.050Z*

I’ll let Dan speak to this, but in the past when we have been missing labware during a PC re-install/setup we would have to copy that .tml file over from another system/location to the file path shown in the error. Hoping that helps!

---

## [Reply #11] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-03-15T19:33:51.229Z*

Hi [@HamiltonUser](/u/hamiltonuser),

[@Kastronaut](/u/kastronaut) is correct, the best way to resolve this type of issue is to carry over the missing labware files from another computer/previous install and place in the directory listed in the error. Package files in which the “original Hamilton files” were exported can also resolve this as long as “Import original Hamilton files” is selected during the Import process on the “Import Modes” window.

All that said, this labware definition in particular can also be added using the Hamilton Software Support tool. This definition is found in the “Old Labware” section at the bottom of the list, in particular under “Old Tip Carriers”.

![image](images/3097_001_887b83ba694738e0065a1510e8abad258eaf480b.png)

I typically don’t add the “Old Labware” on an install, but it’s there for backwards compatibility purposes. There isn’t a downside to adding all of the “Old Labware” other than crowding the Labware folder and the Labware menu when building a Deck Layout.

Thank you,  
Dan

---

## [Reply #12] Jackson (@HamiltonUser)
*Posted: 2024-03-26T19:09:28.719Z*

Alright… back with another error message ![:grinning:](https://labautomation.io/images/emoji/twitter/grinning.png?v=12 ":grinning:")

This time it’s when I was going to actually water test our main method, it seems to be some sort of firmware error that I’m getting. I’ve never seen this one before, and not sure what version it’s wanting me to be using?

![image](images/3097_001_7fd904d3d6a739e854f754e1ded900d24a1d67e5.png)

---

## [Reply #13] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-03-26T19:56:31.052Z*

Would you be able to upload a run trace from when the error occurred as well as a communication trace from the day the error occurred? The communication trace will be in the following location:

HAMILTON\LogFiles\HxUsbCommTraceYYYYMMDD.trc

One of the firmware modules downloaded onto the components of your STAR is not compatible with the expected compatibility list for the version of VENUS which was (re)installed. It is likely that one or more firmware modules were upgraded on your STAR prior to the PC failure and VENUS reinstallation. When this occurs, the firmware compatibility list is updated by service to allow for the system to run without error.

The requested files can uploaded [here (password Hamilton24).](https://download.hamiltonsupport.com/wl/?id=l5J9xI1LzfBMAkUAmW4M2EGsgCVNz0Kq)

Thanks.

-Nick

---

## [Reply #14] Jackson (@HamiltonUser)
*Posted: 2024-03-26T20:06:18.914Z*

Thanks Nick. Both files have been uploaded. The run aborted with the above message as soon as run control was opened with the live method, so it’s pretty short!

---

## [Reply #15] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-03-26T20:28:51.167Z*

Thanks for the prompt file upload. Can you please confirm the version of VENUS installed? If there is any doubt in exact version you can run the following application.

C:\Program Files (x86)\Hamilton\Bin\HxVersion.exe

Thanks.

---

## [Reply #16] Jackson (@HamiltonUser)
*Posted: 2024-03-27T16:57:13.865Z*

[![image](images/3097_001_e16897cee111acf6929fc15756071f89caee5eef.png)

image709×305 7.2 KB](images/3097_001_e16897cee111acf6929fc15756071f89caee5eef.png "image")

---

## [Reply #17] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-03-27T17:20:23.684Z*

Ah I see.

It appears that this system was previously upgraded to VENUS 6, which required a firmware upgrade to the dual processor.

VENUS 4 was installed on the new PC, which isn’t compatible with that version of firmware by default.

I recommend that VENUS 4 be uninstalled and VENUS 6 be reinstalled. I will have local support reach out to you in case you would like any assistance.

Thanks.

-Nick

---

## [Reply #18] Jackson (@HamiltonUser)
*Posted: 2024-03-27T17:28:35.572Z*

Thanks Nick, that would be great. Now that I know how to quickly access VENUS version, in the future, would there be any way for me to quickly check which version/firmware the STAR itself is running?

---
