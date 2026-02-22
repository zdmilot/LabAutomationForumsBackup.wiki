# Hamilton Mixing 96-Head Retraction

- **Topic URL:** https://labautomation.io/t/hamilton-mixing-96-head-retraction/1042
- **Topic ID:** 1042
- **Total Posts:** 9

---

## [Question #1] Bailey Randolph (@randob)
*Posted: 2023-02-08T15:47:36.172Z*

Hello,  
I have a 96 well plasma cleaner from IonField installed on my Hamilton Vantage deck. I am trying to aspirate and dispense with the 96-channel head in that position on the deck consecutively for 30 seconds. Right now, in between the aspirate and dispense steps the head is retracting up out of the plasma cleaner turning it off. Is it possible to set a fixed height for the head to remain at to “mix” up and down without coming out of the plasma cleaner?

I just want to note that I have explored a lot of the advanced options including the Z-move step in the dispense advanced options, turning off liquid level detection in both the aspiration and dispense steps, and our fixed height for both the steps is set to 0. Any thoughts?

---

## [Reply #2] Kyle Cook - www.GeNovu.com (@KyleCook_GeNovu)
*Posted: 2023-02-08T16:41:23.898Z*

It’s built into the firmware that on completing any step the head will return to Z travel before executing the next step.

Can you use a single Aspirate Step with the aspirate volume set to 0 and Mix Cycles = 30 and Mix Volume = whatever volume you are mixing?

If you want to do it in Aspirate and Dispenses you’ll need to roll your own firmware command library.

---

## [Reply #3] hoai nguyen (@chips-a-hoai)
*Posted: 2023-02-08T17:41:07.678Z*

Disable liquid following in the advance feature.

I was looking at that technology. How is it working?

---

## [Reply #4] Bailey Randolph (@randob)
*Posted: 2023-02-08T17:53:51.520Z*

Hi, I am assuming that you are talking about the plasma cleaner, we have done only limited testing and have not conducted any testing on actual samples. But in theory and from the testing that we have done thus far it seems promising!

---

## [Reply #5] hoai nguyen (@chips-a-hoai)
*Posted: 2023-02-08T18:05:06.572Z*

Awesome! Please keep us updated on your results. A lot of interest in saving the planet ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #6] Henning Gram Hansen (@HenningGramHansen)
*Posted: 2023-02-16T14:48:52.835Z*

I agree with [@KyleCook\_GeNovu](/u/kylecook_genovu)’s suggestion. Use the prerinsing/mix option under “Customize…” → “Advanced aspirate” in a “CO-RE 96 Head Aspirate” step should do the trick.

I am also interested in the IonField Systems plasma-cleaning technology - and I have been in contact with the company. I am curious to know more about your experience with this technology. How easy/difficult has it been to implement the plasma-cleaning device on your Hamilton Vantage, which tips are you cleaning and what are the tips being used for (application).

---

## [Reply #7] Bailey Randolph (@randob)
*Posted: 2023-02-20T16:28:25.771Z*

Hello,

It has been quite easy to install the plasma cleaner onto the deck. We have the Hamilton think that it is pipetting to a plate on a liquid waste rack. Then you can teach the position in the editor. From there we ended up using the prerinse mixing and then had it “dispense” above the wells of the plasma cleaner to make sure that the sensor would not be triggered again. We are trying to use the tips for media dispensing into a 384 well plate. (Have not conducted testing on whether or not the cells could be damaged from the cleaning cycles). But the tips we are using are the 300uL conductive filtered black tips from Hamilton, and they seem to be withstanding the 3 cleanings that we are aiming to do. (Just trying to dispense into all quadrants of the plate without changing tips). Since the media is also a more viscous material we are implementing a water wash in between from the dispense of the media into the plate and before the cleaning in the plasma cleaner.

I will have more updates as we are able to commence more testing. I hope this helps!

---

## [Reply #8] Gellator (@Gellator)
*Posted: 2023-05-04T22:58:45.574Z*

This worked great for me thank you for this tip.

---

## [Reply #9] Bailey Randolph (@randob)
*Posted: 2023-12-14T19:13:27.486Z*

Hello Everyone,

I wanted to follow up on this topic and state that the plasma cleaner testing did indeed clean the tips of drug but only of certain drugs. We discovered that the more cyclic rings/ complex chemical structures the drugs had the more difficulty we had removing it from the tips without melting the tips. So I would recommend this device for qPCR setups etc that do not require complex drugs. I hope this helps!

---
