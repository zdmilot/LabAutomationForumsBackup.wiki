# Starlet 16 Channel - Pipetting 32 to 24 Tube Carrier

- **Topic URL:** https://labautomation.io/t/starlet-16-channel-pipetting-32-to-24-tube-carrier/4740
- **Topic ID:** 4740
- **Total Posts:** 4

---

## [Question #1] Aaron (@Ron)
*Posted: 2024-10-20T17:52:20.502Z*

[![Desk--16 Channel](images/4740_001_b8e8dda12294943654933e98956027559b79f1ff_2_690x423.jpeg)

Desk--16 Channel866×532 90.2 KB](images/4740_001_b8e8dda12294943654933e98956027559b79f1ff_2_690x423.jpeg "Desk--16 Channel")

I am just wondering if there are any ways to program a 16-channel Starlet to pipet samples from a 32-tube carrier to a 24-tube carrier for batch-like processing. The Deck areas for random access 16 channels say no, but I just want to verify.

Thanks in advance!

---

## [Reply #2] Kalpesh Gupta (@Kalpesh)
*Posted: 2024-10-20T22:12:00.306Z*

there is a library which u can use which change sequence based on where the channels can reach. it is called Channel\_check\_Access\_V2

---

## [Reply #3] Pascal Houtzager (@Pascal)
*Posted: 2024-10-21T07:25:55.813Z*

Random Access is a thing here…

Can you access your positions?

[![image](images/4740_001_8476cb5330ed6b3204f8ceef5565cf4e96378e11_2_690x389.png)

image791×446 41 KB](images/4740_001_8476cb5330ed6b3204f8ceef5565cf4e96378e11_2_690x389.png "image")

This means that you should sort your sequences and use the option “Keep Channelpattern” as an option.

If you wish to read more : Venus 5 programmers manual, page 183

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-10-21T13:49:38.533Z*

Hi [@Ron](/u/ron) ,

The STAR Channel Tools :: CHAN\_ACCESS\_Sort2Sequences function will allow the pipetting that you described without running into channel access restrictions. STAR Tip Tools :: Optimized1mLTipPickup2 function will perform the same action but for tip pick up as well.

The demo method that includes both libraries can be downloaded [here.](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FSTAR%20Tools%20Demo%20240507.pkg&mode=grid&download=1)

[![image](images/4740_001_d7d39e7dcd95e0004a692821a893cef200369bf0.png)

image1185×818 73.5 KB](images/4740_001_d7d39e7dcd95e0004a692821a893cef200369bf0.png "image")

---
