# Connect method with a different layout

- **Topic URL:** https://labautomation.io/t/connect-method-with-a-different-layout/4759
- **Topic ID:** 4759
- **Total Posts:** 3

---

## [Question #1] Dominik Buchner (@dominik.b)
*Posted: 2024-10-23T14:08:02.978Z*

Hi there,  
maybe an easy question but I did not find it in VENUS. The way I create my methods is by first creating the layout and then adding the method so they are connected. Whats the easiest way to connect this method to a different layout? I need to exchange some tubes on the deck but the method remains the same, however I cannot exclude that I want to go back to the tubes we used to far, therefore it would be handy to still have the old layout as well!

best  
Dominik

---

## [Reply #2] hoai nguyen (@chips-a-hoai)
*Posted: 2024-10-23T14:29:27.417Z*

Library → Attach System Deck…

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-10-23T17:07:41.754Z*

Open the method editor and the method you want to link to a new system deck. Go to Method->Instruments and Smart Steps:

![image](images/4759_001_635a9deb6f5a3118eb3b8e19d874a992aa40a141.png)

In Instruments and Smart Steps, it shows the current System Deck File associated with the method. Select Browse to select a different layout file.

![image](images/4759_002_9d6ab6446082d7f462a60b78a752e5ba3b5b639d.png)

---
