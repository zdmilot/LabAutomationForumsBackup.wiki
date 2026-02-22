# Using check if plate is present on Autolys rack

- **Topic URL:** https://labautomation.io/t/using-check-if-plate-is-present-on-autolys-rack/3986
- **Topic ID:** 3986
- **Total Posts:** 7

---

## [Question #1] Mark Byrne (@mnb18)
*Posted: 2024-07-10T22:14:10.533Z*

Hello everyone! I want to add a plate tap post rack placement for the Autolys racks. After looking into the rack definition and container definitions I realized that the .ctr for the Autolys tubes are just the outer tube. The inner tube and cap are not accounted for. This makes for a pretty violent plate tap and z step loss. considering how the “top of labware” is calculated based off the container depth and where it sits, is there anyway to add something in the labware properties (for example the heights for the cap distance and lift and lock for robotic channels) but have this be applicable for any of the core grip movements? Though the ctrs loaded are at this height when being transported there is a +10mm on top of the container. Any ideas and guidance would be greatly appreciated! Thank you so much!

---

## [Reply #2] bowlineknot (@bowlineknot)
*Posted: 2024-07-10T23:05:37.944Z*

Oh, that sounds hard to get around.

Why are you using check plate feature on the Autolys? To push/seat the rack with plate check or confirm that the rack movement was performed correctly? Is one side of the Autolys rack weighed with tubes but not the other side?

---

## [Reply #3] Mark Byrne (@mnb18)
*Posted: 2024-07-10T23:57:46.605Z*

[@bowlineknot](/u/bowlineknot) you hit the nail on the head. That is definitely one of the instances where the plate tap would be great to have. I’ve tried a bunch of different things. There’s always a workaround in Venus but I’m stuck with this one. Is there something funky I could do with a cover definition, it was a thought I had. But at the same time I’m trying to simplify the code in our methods. I even thought of maybe a ctr swap before and after each movement step, but that could get a little messy too. Thank you so much [@bowlineknot](/u/bowlineknot) please let me know if you think of anything!

---

## [Reply #4] bowlineknot (@bowlineknot)
*Posted: 2024-07-11T15:59:28.663Z*

I have two ideas that don’t involve using the plate check option.

If you can use another carrier, one MFX carrier with sloped metal tabs position. That might help with the rack sliding into place correctly without using the plate check. I’m assuming you have the plastic tabbed plate positions.  
![image](images/3986_001_715834f047c085edc889cf2675afffada6ed2718.png)

Another option is to increase the plate press on distance to push the rack into the deck position during the plate movements. Default is 1mm.  

[![image](images/3986_002_e1a09a97237c81fa7d2d7175d70d962dadf8aa28.png)

image719×331 15.9 KB](images/3986_002_e1a09a97237c81fa7d2d7175d70d962dadf8aa28.png "image")

---

## [Reply #5] Mark Byrne (@mnb18)
*Posted: 2024-07-11T16:43:05.729Z*

[@bowlineknot](/u/bowlineknot) thank you so so much!

I am going to try an increase in the plate press next, something that I didn’t try because of the “plate tap” tunnel vision.

It is funny that you mention the slopped plate pedestal. That was one of my thoughts as well to try and mitigate a movement error from retrieving the balance rack out of the SBS centrifuge. Another issue we have seen a lot is when the centrifuge moves the rotor so the CO-RE paddles can get the rack, the “play” in the x shifts the labware right. When the CO-RE paddles grip the rack, its gripped more left causing placement errors. Which ultimately could lead to rack cancelations. The sloped plate pedestal for this particular issue did not solve that unfortunately. [@bowlineknot](/u/bowlineknot) Is this something you have seen? This has been haunting me. Is there some functionality in the the CO-RE transport library/ centrifuge teaching methods that mitigate this off center rack transport?

---

## [Reply #6] bowlineknot (@bowlineknot)
*Posted: 2024-07-11T18:36:51.132Z*

It’s a very common issue to see with plate movements in general. When I’m trying to dial in plate movements I have a test method that just loops over all the plate movements from start to finish. I use my phone to record movements and adjust the teach points on the deck layout based on what I see/record.

For the play you see in the centrifuge, I would teach the centrifuge plate position to where the rack would “rest”, in your case the right if possible. If not you can use one of the virtual labware libraries (HSLLabwrAccess - Labware Access Library) to shift your labware on the position to the right before pickup.

---

## [Reply #7] cdm (@cdm)
*Posted: 2025-08-18T22:02:08.747Z*

[@mnb18](/u/mnb18) - i have been dealing with this. Specifically with the balance rack because of the wiggle room after the centrifuge is really problematic. Hamilton apps came and reduce speed of the x for transport across the deck and z when placing. They also set up with error handling if there is a z drive error. the intOpenGripRelease is whatever your normal grip width is + 4mm.

[![image](images/3986_001_496917e06b2f0ac64c0631206aecaea84eb598c3_2_690x337.png)

image1544×755 262 KB](images/3986_001_496917e06b2f0ac64c0631206aecaea84eb598c3_2_690x337.png "image")

---
