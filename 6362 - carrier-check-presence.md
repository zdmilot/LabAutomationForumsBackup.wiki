# Carrier Check Presence

- **Topic URL:** https://labautomation.io/t/carrier-check-presence/6362
- **Topic ID:** 6362
- **Total Posts:** 6

---

## [Question #1] Lost_in_Automation (@Lost_in_Automation)
*Posted: 2025-07-31T18:45:15.540Z*

Is there a library/command that checks the presence of a carrier without having to unload and reload the carrier?

---

## [Reply #2] bowlineknot (@bowlineknot)
*Posted: 2025-07-31T19:03:37.124Z*

Autoload Library

Detect Carrier Presence.  

[![image](images/6362_001_5035c8d82d65d78130ecc4e7db5e1509540ad96a_2_690x356.png)

image1601×827 53.7 KB](images/6362_001_5035c8d82d65d78130ecc4e7db5e1509540ad96a_2_690x356.png "image")

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-07-31T19:17:08.551Z*

The Autoload Library returns true / false if the carrier is detected on the load tray. Here’s a link to the [check carrier presence library](https://download.hamiltonsupport.com/wl/?id=PwEUadookZfzLuFd1xht9QBJz67OJRzF) that can return if a carrier is already loaded on the deck.

---

## [Reply #4] Lost_in_Automation (@Lost_in_Automation)
*Posted: 2025-07-31T19:47:04.116Z*

Thank you! This is what I was looking for.

---

## [Reply #5] Jon (@jlam036)
*Posted: 2025-11-07T21:33:44.554Z*

Hey! Maybe you can help me out with this. I was wondering if there was a library where I can move the Carrier Presence Check up or down on the Vantage? For example when I call a load labware, I can see that the Carrier Presence Checker move upwards and back down once the import is completed.

---

## [Reply #6] Matthew Smith (@MatthewSmith_Hamilton)
*Posted: 2025-11-10T22:15:36.295Z*

Hi [@jlam036](/u/jlam036),

I do not know of a library that moves the carrier presence sensor up and down on a VANTAGE. The sensor that I believe you are referring to is a laser reflex light sensor behind the VANTAGE power button and it serves two main purposes:

1. Scan for the presence of labware located on the various sites of a carrier being loaded.
2. Scan to see if carriers are in breach of the loading tray when the loading tray goes to close.

The VANTAGE system by default (without a prior “unlock” command) runs with the loading tray in the up position. This means that carriers should not typically stay resting out on the loading tray. For example, you cannot call an “unload” command in VENUS and then a “load” command for the same carrier. Instead you just call a single “load” command and the IDL will both unload and reload that carrier. And it is within the load command that you have the ability to control a single position where that reflex sensor moves to:  

[![image](images/6362_001_b24dde8e04d01d584e4b810f024ae6ddb9cc8ec3.png)

image802×537 38.3 KB](images/6362_001_b24dde8e04d01d584e4b810f024ae6ddb9cc8ec3.png "image")

  
Highlighted in the red box in the image above, you have Detect set to On, check the box for a custom location, and then you pick a z-height for the laser to go to and a scan width that is applied to each site of the carrier. The help menu here can also direct you in picking acceptable values.

Is there anything additional that you would like to use this sensor for?

Matt

---
