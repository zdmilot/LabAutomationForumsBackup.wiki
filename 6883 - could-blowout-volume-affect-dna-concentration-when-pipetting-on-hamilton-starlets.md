# Could blowout volume affect DNA concentration when pipetting on Hamilton Starlets

- **Topic URL:** https://labautomation.io/t/could-blowout-volume-affect-dna-concentration-when-pipetting-on-hamilton-starlets/6883
- **Topic ID:** 6883
- **Total Posts:** 9

---

## [Question #1] fireck (@fireck)
*Posted: 2025-11-17T20:00:07.310Z*

We are having issues where it seems our robot is pipetting more liquid into the plate when our DNA samples have higher concentrations. Our plates have lyophilized liquid in them. We are thinking it’s the blowout volume. Any experience with this?

---

## [Reply #2] Christina (@Christina)
*Posted: 2025-11-17T20:50:16.204Z*

Do you find that the higher concentration samples are more viscous? Because that would certainly have an impact on the volume aspirated or dispensed. You may have to optimize the liquid class for viscous liquids if this is the case.

---

## [Reply #3] bowlineknot (@bowlineknot)
*Posted: 2025-11-17T22:11:11.244Z*

I found that the submerge/aspiration height can dictate how much of the highly concentrated DNA sample is stuck to the outside of the tip and how much is subsequently transferred when dispensing into the destination container. Also the volume transferred for high concentration DNA samples may be lower than low concentration DNA samples especially in normalization workflows and you will have to set the lower limit of volume transferred according to tip types, 50uL/300uL/1000uL etc.

Depending on what your DNA sample compositions is: buffered water, solvents etc it can change how the DNA sample will behave in high vs low concentration. You may have to design separate liquid classes for each.

---

## [Reply #4] cdm (@cdm)
*Posted: 2025-11-17T23:59:48.785Z*

When you say higher DNA concentrations - how high do you mean?

---

## [Reply #5] bowlineknot (@bowlineknot)
*Posted: 2025-11-18T19:36:11.434Z*

I don’t recall off the top of my head.

I suggest that you have some representative samples at low, mid, and high concentration that you expect in your process and test the liquid class and see how it performs to define the limits in your process.

---

## [Reply #6] fireck (@fireck)
*Posted: 2025-11-18T20:20:41.131Z*

There really is no difference is viscosity that we can see, we are seeing issues with the 50ng concentrations

---

## [Reply #7] fireck (@fireck)
*Posted: 2025-11-18T20:21:05.194Z*

Around 50ng

---

## [Reply #8] fireck (@fireck)
*Posted: 2025-11-18T20:21:59.878Z*

This is what we have right now and we are still seeing this issue

---

## [Reply #10] Christina (@Christina)
*Posted: 2025-11-19T14:35:53.872Z*

-What is the volume of liquid that you are dispensing and are you sure that it is consistently a problem with just the high yield samples?  
-How much extra volume is being dispensed with the high yield samples?  
-Do you have a liquid class that you can share so we can see what’s being used currently? If it’s a low volume dispense (sub 10ul) you may want to work with your Hamilton Apps Scientist to create a specific liquid class for this dispense.

---
