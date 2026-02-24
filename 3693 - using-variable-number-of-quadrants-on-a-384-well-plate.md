# Using variable number of quadrants on a 384 well plate

- **Topic URL:** https://labautomation.io/t/using-variable-number-of-quadrants-on-a-384-well-plate/3693
- **Topic ID:** 3693
- **Total Posts:** 3

---

## [Question #1] Nadia  (@kalomorich)
*Posted: 2024-05-22T15:32:32.897Z*

My method uses a variable number of 384 well plates (fed in with a .txt file with the number of plates). For each plate, currently I have set 4 loops (assuming the plate is full) to asp/dispense from all four quadrants. I want to account for partial plates and need ideas on how i can execute. For example, if the first plate is FULL, it will have 4 loops but if the second plate only has quadrant 2 and 3 how can I only stamp from those 2 quadrants (which is a variable, plate dependant)? TIA ![:sunny:](https://labautomation.io/images/emoji/twitter/sunny.png?v=12 ":sunny:")

---

## [Reply #2] Cole Ponsi (@cponsi)
*Posted: 2024-05-22T18:19:16.300Z*

Hi there!

I would suggest building an array of sequences that you populate based on your input file. You would first have to define a sequence for every quadrant of every plate on your deck, and store them all in a list. Then, once you’ve read your input file (or even as you are reading it), iterate through the list. If the sequence at your current loop index is used in the run, then add it to a separate array. Otherwise, just skip it. Later, in your liquid handling, you can just loop over your new array until you’ve used every sequence in it.

Let me know if this helps! ![:grin:](https://labautomation.io/images/emoji/twitter/grin.png?v=12 ":grin:")

---

## [Reply #3] hoai nguyen (@chips-a-hoai)
*Posted: 2024-05-24T15:27:58.392Z*

I would use Sequence: Set End Position.

---
