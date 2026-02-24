# VirtualLabware MoveSeq

- **Topic URL:** https://labautomation.io/t/virtuallabware-moveseq/3109
- **Topic ID:** 3109
- **Total Posts:** 4

---

## [Question #1] Dominik Buchner (@dominik.b)
*Posted: 2024-03-04T15:41:51.438Z*

Hi all,  
another question to VENUS:  
I need to pool samples in a 50 mL falcon tube and drain the tip in jet mode. Sometimes this leaves a bubble at the end of the tip that drops / complicates the next aspiration. My idea is to use the virtuallabware\_v2::MoveSeq funtion to “move” the falcon tube in X direction so that I can dispense to the wall of the tube instead of in the middle. However, there’s not documentation about this function, I could guess, but this involves some danger of a crash. So short question:

[![image](images/3109_001_45235274300a0bf8f93831a904134aa797119758.png)

image808×402 15.2 KB](images/3109_001_45235274300a0bf8f93831a904134aa797119758.png "image")

Would this call move destination seq 30 mm to the right?  
What does the MoveSeqAll function do?

Quick Addon: My preferred way would be to do a surface dispense, however, I do not know the volume in the tip / it varies depending on how many samples I pool. There is no “drain tip to surface” right? Is there another workaround?

best  
Dominik

---

## [Reply #2] hoai nguyen (@chips-a-hoai)
*Posted: 2024-03-04T15:48:55.498Z*

“Would this call move destination seq 30 mm to the right?” yes. just remember to move it -30 mm once you are complete unless it’s a temporary sequence.

“What does the MoveSeqAll function do?” I believe this moves all labwares in that sequence in case your sequences contains more than one labware.

“Quick Addon: My preferred way would be to do a surface dispense, however, I do not know the volume in the tip / it varies depending on how many samples I pool. There is no “drain tip to surface” right? Is there another workaround?” You can store the remaining volume in some variable. There is a blowout dispense, but I forgot if it does liquid sensing.

---

## [Reply #3] Gareth Price (@Gareth)
*Posted: 2024-03-05T09:22:29.129Z*

Have you tried “side touch” dispense mode?

![image](images/3109_001_7cc47458fa4ee8cc6538a10fc56ab8f4c9255903.png)

---

## [Reply #4] Dominik Buchner (@dominik.b)
*Posted: 2024-03-05T10:15:48.917Z*

Yes but the maximum movement there is 4 mm I think which only works for PCR plates. So this does not work for my falcon tubes.

I now did a work aorung with surface empty which works, I just have to keep track of the volumes in the tip and pass an array of volumes to the dispense. And catch the error for the first dispense where the tube is still empty. It is kind of ugly but it works ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---
