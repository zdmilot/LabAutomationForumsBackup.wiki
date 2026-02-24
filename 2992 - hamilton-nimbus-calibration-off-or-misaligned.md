# Hamilton Nimbus Calibration Off or Misaligned?

- **Topic URL:** https://labautomation.io/t/hamilton-nimbus-calibration-off-or-misaligned/2992
- **Topic ID:** 2992
- **Total Posts:** 5

---

## [Question #1] mitchsee (@mitchsee)
*Posted: 2024-02-15T18:10:00.385Z*

Hello all,

First time posting to this forum and also pretty new to the Hamilton Venus software… but I have a Hamilton Nimbus in our lab and trying to run a basic hit pick method. It works great in the simulation mode but when it gets to the actual instrument run, the channels aren’t aligned and the fourth channel comes down outside of the tip box. I opened the Calibration application and run the Check Channel Calibration, which told me a re-calibration is recommended. So I calibrated the LLD and Z. Is there a way to calibrate the X and Y? Or a way to teach the liquid handler where the tip box is so it can pick up tips from all four channels?

[![20240213_125116](images/2992_001_58ee6f703cd869242638d2499f46ceefd8c9f816_2_375x500.jpeg)

20240213\_1251161920×2560 366 KB](images/2992_001_58ee6f703cd869242638d2499f46ceefd8c9f816_2_375x500.jpeg "20240213_125116")

Thanks in advance!

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-02-16T13:37:04.541Z*

Welcome to the forum! Sorry to hear about the issue, but I wouldn’t suspect this to be a calibration issue at first. It may be more related to your deck layout. If you could provide the system serial number, an [export of the method](https://download.hamiltonsupport.com/wl/?id=y55hFdqfCum6gasMLTXoMptoQfOMtpTi), and a trace file from a run where the 4th channel couldn’t pick up a tip, that would help with troubleshooting further.

You can upload files to [this shared folder](https://download.hamiltonsupport.com/wl/?id=ztUaBHqQBnYresCYx5l1CG5rosE3ToFQ). Password is Hamilton23.

---

## [Reply #3] mitchsee (@mitchsee)
*Posted: 2024-02-16T18:11:17.361Z*

Thank you for the response! It’s good to be here. We’re hoping to accomplish some cool things with our liquid handler. The serial number is NMBSDG1650

I uploaded the files into the temp folder. The method is a copy of the example method in the Venus Programmers Guide. In the example trace file I sent, three channels were off on the run this time.

Appreciate your help!

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-02-16T21:58:33.946Z*

The deck layout defined in your method is for a 3 x 4 deck (below), but it appears you have a 2 x 4 Shift and Scan deck.

![image](images/2992_001_4417023a8da7fbd0309eb050f68bfb9b8d866fd9.png)

To change it, you can go to the System Configuration Editor:

![image](images/2992_002_df29b9d4054bee0400ee91ba3b51f19bc2d5ebe2.png)

Go to the Deck Configuration:

[![image](images/2992_003_6bdbf23f4f89eda287c0265beecfde9085e74356.png)

image747×543 37.8 KB](images/2992_003_6bdbf23f4f89eda287c0265beecfde9085e74356.png "image")

Select the 2 x 4 Shift and Scan option and select OK and then Save and exit the configuration editor.

[![image](images/2992_004_573848a57f7ea0a24f1e2b0b5269bf0e3d78a0c0_2_618x500.png)

image827×669 47.3 KB](images/2992_004_573848a57f7ea0a24f1e2b0b5269bf0e3d78a0c0_2_618x500.png "image")

Your deck layout will then need to be modified to snap the pedestals back into place.

![image](images/2992_005_691348363a9703d881f6767aa566d1e8d30e2310.png)

---

## [Reply #5] mitchsee (@mitchsee)
*Posted: 2024-02-19T18:44:08.436Z*

This is amazing, thank you so much Eric! That fixed our issue and we’re running methods without any issues now.

---
