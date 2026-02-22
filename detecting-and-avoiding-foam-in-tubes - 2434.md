# Detecting (and avoiding) foam in tubes

- **Topic URL:** https://labautomation.io/t/detecting-and-avoiding-foam-in-tubes/2434
- **Topic ID:** 2434
- **Total Posts:** 23

---

## [Question #1] Dominik Buchner (@dominik.b)
*Posted: 2023-11-14T10:26:37.264Z*

Hi there,  
I’m back with another problem:  
At the beginning of my workflow, I have to transfer samples from tubes to plates. The samples are lysed in an SDS-containing buffer and after bead-beating and incubation a bit of foam remains even after long centrifugation.  
I know that cLLD and pLLD in combination can be used to detect foam on a liquid however, I struggle to implement it in an elegant way.  
So I’m wondering if I could get any guidance regarding this topic:

1. Any ideas how to get rid of the foam in the tubes (would be the easiest)
2. If I want to solve this programmatically:  
   Use dual LLD in a first aspirate, cancel the aspirate in case of a difference larger than 2 mm, retrieve the lower value (should be the liquid surface), and perform a second aspiration at that height.

To further complicate things: I cannot redispense into the tubes, since there is a tissue pellet on the bottom that cannot be disturbed.

Any input here would be awesome,  
best  
Dominik

---

## [Reply #2] Evan (@evwolfson)
*Posted: 2023-11-14T13:49:53.966Z*

Is there an expected volume where you could use a fixed height aspiration near well bottom (at slow speeds as to not disturb the pellet) to avoid the foam?

Similarly, is it possible to add a small volume of something like mineral oil prior to beating to prevent foam in the first place? It is likely easier to detect an oil layer rather than a foam layer at the transfer step.

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-11-14T14:03:07.371Z*

Can you clarify - are you looking to detect foam or just move past the foam to aspirate the liquid in the tube? If the latter, you could just use pLLD by itself. I have used that approach oftentimes when dealing with patient samples where occasionally there are some with more bubbles/foam which triggers cLLD. Switching to just pLLD and disabling cLLD helped make the transfers more consistent.

---

## [Reply #4] Dominik Buchner (@dominik.b)
*Posted: 2023-11-14T14:06:28.876Z*

Fixed height is not an option as the pellets will differ in size. Mineral oil might be possible, I’ll check this out.

---

## [Reply #5] Dominik Buchner (@dominik.b)
*Posted: 2023-11-14T14:07:58.217Z*

I just need to move past the foam to aspirate the liquid. Any recommendations on the pLLD sensitivity settings? Sounds like the easiest solution to me ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #6] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-11-14T14:09:56.920Z*

From tubes, probably the default or low sensitivity would work. I rarely found I have to change LLD settings from default.

---

## [Reply #7] Dominik Buchner (@dominik.b)
*Posted: 2023-11-14T17:15:42.509Z*

Just tested it. Even with the low sensitivity the pLLD still seems to be to sensitive in this case. So I guess I have to opt for a combination of pLLD and long centrifugation. Or does anybody else have another good idea?

---

## [Reply #8] JDH (@jdhawkins15)
*Posted: 2023-11-14T19:30:50.031Z*

Would the phase aspiration step in the star pipetting tools library work for this problem?

I’m also looking to solve a somewhat similar issues, would like for robot to distinguish between two layers (water and an immiscible organic solvent) and draw from specified one but pLLD and TADM haven’t proven to be successful for me. Any suggestions would be appreciated! ![:hugs:](https://labautomation.io/images/emoji/twitter/hugs.png?v=12 ":hugs:")

---

## [Reply #9] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2023-11-14T20:48:13.605Z*

Hi [@jdhawkins15](/u/jdhawkins15) ,

For [@dominik.b](/u/dominik.b) 's issue, Phase Aspiration would not help, but for your 2 phase question that function will work.

Assuming the Organic is floating on top, you can call the PIP\_PhaseAspiration function using pLLD to remove the top layer until the TADM band (lower band) has been crossed. You just need to collect TADM data for the top layer and draw the bottom band so that when it aspirates into the water layer it crosses the band. Below is an example TADM graph of 2 immiscible liquids being detected using TADM.

[![image](images/2434_001_5de52278827bc725768d0924715fa051ebb13e75.png)

image982×441 4.19 KB](images/2434_001_5de52278827bc725768d0924715fa051ebb13e75.png "image")

The errored bands are the transition points in which the new liquid is detected and the aspiration stops. Then the channels dispense back what was aspirated to prevent carry over to the target location.

I would suggest making a new topic if further discussion is needed though, to prevent the original question from being lost.

---

## [Reply #10] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2023-11-14T20:50:30.259Z*

Do you know how much volume is in the tube to begin with? A back calculation of the container may be an option to determine the fixed height that would be under the foam.

---

## [Reply #11] Dominik Buchner (@dominik.b)
*Posted: 2023-11-14T21:25:56.837Z*

Unfortunately not. I start with tube’s that contain 1 ml of a mixture of tissue / soil and ethanol. I remove the ethanol in a first step and then add a fixed volume of lysis buffer, however the total volume in the tube is then the sum of the tissue pellet plus the additional liquid.

The problem mostly occours with the negative controls since they seem to build more foam, the actual samples are mostly free of foam after 3 Minutes of centrifugation. I thought about using antifoam, but that is quite expensive. Another option would be to store the tubes for one night after lysis and then only centrifuge, however that limits my throughput.

---

## [Reply #12] JDH (@jdhawkins15)
*Posted: 2023-11-14T21:37:58.619Z*

thank you so much! Will try and if I’m still having issues will make a new thread. ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #13] Bradley Bare (@BirdBare)
*Posted: 2023-11-15T01:46:35.182Z*

Could you use TADM coupled with continuously decreasing aspiration heights to find the liquid level then start an aspiration at that height?

We know that foam/bubbles gives a super choppy pattern where a proper aspiration is predictable.

What follows is a half-baked idea:

- You start at a fixed height in the tube and aspirate with liquid following
- Your TADM curve is set per a correct aspiration in your liquid
- During aspiration with liquid following 3 things can happen. 1: You only aspirate air meaning you have not reached foam nor liquid yet and TADM throws an error. 2: You start to aspirate foam and TADM throws an error. 3: You are in the liquid and the aspiration was successful.
- In cases 1 & 2 above you will retry the aspiration moving down by a certain fixed height increment and try to aspirate again.
- Eventually you will successfully aspirate the liquid for all channels. You can then dispense in the plate.

IDK it’s an idea ![:person_shrugging:](https://labautomation.io/images/emoji/twitter/person_shrugging.png?v=12 ":person_shrugging:")

---

## [Reply #14] Dominik Buchner (@dominik.b)
*Posted: 2023-11-15T05:09:42.970Z*

Thanks for the input, this could actually work, but is really complicated. I’ll also take a look into anti-foaming reagents, they don’t seem to be expensive and would be an easy fix for my problem if they work as intended.

---

## [Reply #15] Me (@luisvillaautomata)
*Posted: 2023-11-15T05:58:49.798Z*

Is this in a plate or tubes? I would personally use an imaging platform or a more modern liquid handling tech.

---

## [Reply #16] Dominik Buchner (@dominik.b)
*Posted: 2023-11-15T06:10:40.023Z*

It is in tubes, could you elaborate how that would help?

---

## [Reply #17] cbcbcbc (@cbcbcbc)
*Posted: 2023-11-15T14:46:06.891Z*

Vision seems useful here. Make/acquire a carrier with cutaways, take a picture, get foam height from the image. You might even be able to get away with traditional image processing rather than ML if the foam is colored differently enough from the rest of the liquid.

---

## [Reply #18] Bradley Bare (@BirdBare)
*Posted: 2023-11-16T00:55:21.661Z*

This shouldn’t be too complicated. The hardest part is creating the curve, but capturing the aspiration errors should be super simple!

I may be able to help in the next year if you are still struggling!

---

## [Reply #19] Dominik Buchner (@dominik.b)
*Posted: 2023-11-16T07:04:19.077Z*

Thanks very much for the offer, I’ll come back to it if I’m still struggling with this in the upcoming year.

I’ll take a look into anti-foaming agents in the meantime. A solution with visuals would also be possible but highly complicated in my setup. The tubes are in 48-well racks and cannot be picked individually in my automation.

---

## [Reply #20] Shastine Keeney  (@Shastine)
*Posted: 2023-11-20T22:03:02.837Z*

If you don’t know how much is in the tube, how do you know how much you are aspirating? How are you avoiding the pellet if you don’t know how large it is?

Without knowing the answers to the above questions, I think that the following might work:

- teach the tube “bottom” so that it is high enough to avoid all pellets
- start at a fixed height that is definitely going to be within the liquid
- turn liquid following to “On”
- set the aspiration mode to “Aspirate All”

It will travel down as it aspirates, until it gets to the “bottom” then it will stay at that position and continue to aspirate until it has finished aspirating the designated volume.

Another option if the foam layer is always around the same depth, set the submerge level to foam height + 2 mm

---

## [Reply #21] Dominik Buchner (@dominik.b)
*Posted: 2023-11-21T06:13:57.978Z*

1. I know how much is in the tube since I add the lysis buffer in the previous step. However, I do not know the ratio between foam and actual liquid.
2. The liquid amount is calculated from what I add before. E.g. the pellet is stored in Ethanol until extraction. I remove the Ethanol with TADM activated and discard the tip when it is clogged. I then add XX uL of lysis buffer and after incubation I remove XX uL - 200 uL of lysate so I have a bit of room. Therefore aspirating as little under the liquid level is desired to avoid the pellet.

BUT: Your suggestion might actually work out fine! But before trying it, I will check out silica-antifoams. They look like a really promising solution, since they seem to be effective at a concentration as low as 30 ppm, which should have no effect on my samples. I’ll keep you updated about this, since it might be interesting to others as well.

---

## [Reply #22] Dominik Buchner (@dominik.b)
*Posted: 2023-11-23T13:07:08.362Z*

So, I got Silicone Antifoam solution from Carl Roth and it effectively inhibits all formation of foam at a final concentration of 100 ppm ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:") Problem solved.

Will perform a testrun tomorrow, but am quite confident that this will work out fine!

---

## [Reply #23] Dominik Buchner (@dominik.b)
*Posted: 2023-11-24T18:05:32.416Z*

Performed my tests and there was no foam formation (that I could not remove with quick centrifugation) whatever I did. Bead-beating, high-rpm incubation…

If someone encounters this problem I can highly recommend silicon defoamer ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---
