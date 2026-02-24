# Bug(?) of the STAR MPH96 Tool Library

- **Topic URL:** https://labautomation.io/t/bug-of-the-star-mph96-tool-library/3586
- **Topic ID:** 3586
- **Total Posts:** 3

---

## [Question #1] Nat (@Nat)
*Posted: 2024-05-07T19:40:40.973Z*

Hello everyone,

I am working with a protocol that uses the STAR MPH96 Tool library back to back. See below for the method:

[![Screen Shot 2024-05-07 at 3.34.27 PM](images/3586_001_28ac1aa391be06890df7a0ad562b55698ffe0f72_2_226x250.jpeg)

Screen Shot 2024-05-07 at 3.34.27 PM1012×1116 165 KB](images/3586_001_28ac1aa391be06890df7a0ad562b55698ffe0f72_2_226x250.jpeg "Screen Shot 2024-05-07 at 3.34.27 PM")

The protocol works fine except when it needs to restock tips for the second PickUpTips function (picking up tips using the bottom of the MPH for rows)

Apparently, when the library is automatically restocking the tips (without utilizing the CleanUpTip function), it doesn’t offset the head when picking up the tips that are located at the bottom of the tip support. Instead, what happens is that the head simply picks up the tips from the tip support (without offsetting) and places the tips at the bottom of the tip rack.

This is a problem since the robot **thinks** that the tips were placed on the top of the tip rack instead. Because of this, this led to tips being collided when the robot refused to offset when transferring more tips back from the tip support.

This isn’t a problem if the TipPickUp function was set to using the top of the MPH, since the tips are already at the top, but that is not an option for this protocol.

I could insert a CleanUpTip function between the first and second TipPickUp function, but that would waste time for cases when there are already enough rows of tips on the tip support.

Is there a way around this weird bug I found?

Any help is greatly appreciated!

Nat

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-05-08T01:47:32.016Z*

Hi [@Nat](/u/nat) ,

Looks like you found a very specific bug! Congrats! I was able to reproduce the issue and correct it. A new link to STAR Tools has been created and can be downloaded below:

[STAR Tools Demo 240507](https://download.hamiltonsupport.com/wl/?id=p2cL2MvA5VjYFegKgeEgGDKWfUxkms0R)

To properly upgrade STAR Tools, I recommend either deleting or changing the name of the folder ***“C:\Program Files (x86)\HAMILTON\Library\STAR Tools”*** prior to importing. When importing, use recovery mode and select no to all. Make sure any method that uses STAR Tools is not open when importing as well. After the import is done, you should be able to run the method with the updates ready to go.

---

## [Reply #3] Nat (@Nat)
*Posted: 2024-05-08T22:04:32.439Z*

Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton)

Thank you so much! Glad to hear that it was a bug that was fixed in the new version : )

---
