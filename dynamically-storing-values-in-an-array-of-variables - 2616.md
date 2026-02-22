# Dynamically storing values in an array of variables

- **Topic URL:** https://labautomation.io/t/dynamically-storing-values-in-an-array-of-variables/2616
- **Topic ID:** 2616
- **Total Posts:** 7

---

## [Question #1] Nat (@Nat)
*Posted: 2023-12-15T18:55:32.847Z*

Hello everyone,

I am trying to dynamically calculate and store values in an empty array of variables (i.e. n\_rows) using a loop shown below.

[![Screen Shot 2023-12-15 at 1.26.32 PM](images/2616_001_6818bc56c6260d8eaa9d0b054e578ad541306547_2_690x356.png)

Screen Shot 2023-12-15 at 1.26.32 PM1114×576 261 KB](images/2616_001_6818bc56c6260d8eaa9d0b054e578ad541306547_2_690x356.png "Screen Shot 2023-12-15 at 1.26.32 PM")

Number\_of\_samples[Count] is the input in which the values of n1, n2, and n3 are already predefined in a custom dialog. It should be noted that the value of each n and how many n is enabled dynamically changes in each run, which I already defined as number\_of\_productions. According to the traces, everything works fine except for the output n\_rows[Count] since it appears that nothing is being stored in that array. When I replace the array of variables with a single variable, the calculation works but I need that dynamic feature. I also like to avoid copy and pasting the calculation three times for each output variable. To illustrate what I am trying to accomplish loop is this:

First loop: n1\_rows = n1 / 12  
Second loop: n2\_rows = n2 / 12  
Third loop: n3\_rows = n3 / 12

I am not sure if I am missing an extra step or if this is a limitation of the software itself? Any help is appreciated.

-Nat

---

## [Reply #2] bowlineknot (@bowlineknot)
*Posted: 2023-12-15T19:19:26.682Z*

I don’t see it in your screen shot, but is “number\_of\_productions” set to 3 or some other integer?

If n1\_rows, n2\_rows, and n3\_rows aren’t defined and you are adding to the n\_rows array, then it’ll be empty values. Since you are doing the loop after the array declaration and setting. Maybe try setting “n\_rows” to size 3? Alternatively just empty size.

For your loop, maybe try  
Loop start  
temp\_cal=number\_of\_samples[Count]/12  
Array: Set At / Set “temp\_cal” within the array “n\_rows”, add to index “Count” (or add to the end of array)

---

## [Reply #3] Nat (@Nat)
*Posted: 2023-12-15T20:51:48.104Z*

Hi [@bowlineknot](/u/bowlineknot)

Thank you for the response. The “number\_of\_productions” is defined but not shown in the screenshot and it works in my loop. Using an explicit size index does not work in my case because it will fix the value for all loops instead of changing it for each loop. The loop suggestion you provided also did not work. Obtaining the correct value of “temp\_cal” does work but, unfortunately, it fails to set it within the “n\_row” array either way.

I would also like to point out that I need to save each “temp\_cal” to the respective “n\_rows” variable since the value of “temp\_cal” is overwritten after each loop. An example of what I want to achieve:

First loop: “temp\_cal” = 6, set “n1\_rows” as 6  
Second loop: “temp\_cal” = 4, set “n2\_rows” as 4  
Third loop: “temp\_cal” = 8, set “n3\_rows” as 8

---

## [Reply #4] Gareth Price (@Gareth)
*Posted: 2023-12-18T10:45:48.974Z*

I might be misunderstanding what you’re wanting to do, but essentially, you have an array of numbers (number\_of\_samples), and you want to divide each value by 12, the outcome which is then added to the same index in another array (n\_rows). I achieved this by the following:

![image](images/2616_001_7040a91748cfe0bf5ddaa4984a9bb1ad65e576ad.png)

![image](images/2616_002_3d599d5b24d4a870d7ec11763a780a24d9f17818.png)

Is this what you need?

---

## [Reply #5] Nat (@Nat)
*Posted: 2023-12-19T15:20:54.285Z*

This works perfectly for me! It really exciting to learn new tricks in the software and I’m even working if I could do the same with sequences ![:eyes:](https://labautomation.io/images/emoji/twitter/eyes.png?v=12 ":eyes:") Thank you so much!

-Nat

---

## [Reply #6] Nat (@Nat)
*Posted: 2023-12-19T15:26:54.620Z*

Also this post has been resolved. I just don’t know why I can’t edit the main post anymore? ![:confused:](https://labautomation.io/images/emoji/twitter/confused.png?v=12 ":confused:")

Edit: Thank you @/EricSindelar\_Hamilton for editing the post for me!

---

## [Reply #7] Devin (@djunk)
*Posted: 2023-12-21T18:03:41.911Z*

[@Gareth](/u/gareth) where can i find this library ‘TraceLevel’ that contains the ‘TraceArrayHorizontally’ function you used in your solution? I do not believe I currently have any functions that allow me to trace an entire array in one line.

I realized I did have the Library and installed and this thread contains a link to the install wizard:  
<https://forums.pylabrobot.org/t/copying-sequence-arrays-to-other-labwares/1966>

---
