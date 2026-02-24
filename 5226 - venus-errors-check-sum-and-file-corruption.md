# VENUS Errors - check sum and file corruption

- **Topic URL:** https://labautomation.io/t/venus-errors-check-sum-and-file-corruption/5226
- **Topic ID:** 5226
- **Total Posts:** 3

---

## [Question #1] brt110 (@brt110)
*Posted: 2024-12-09T19:32:11.100Z*

Hello,

I’m encountering a number of issues with a VENUS method. I randomly received error:

![check sum failure](images/5226_001_a289c84081a428a780ed7402ff84d7f5c166285e.png)

The method now cannot be saved. As I went to access earlier versions, they are now one by one encountering the same issue and I have lost essentially the entire protocol.

I tried to make a new method to try to salvage my code by pasting the submethods over, but am now encountering this error:

![Hamilton STAR error_20241209](images/5226_002_19574bd5b1da7a362a3eb7266a4076d80dd58194.png)

I have check sum verification disabled in the system config, can anyone please advise why this is happening or how I could recover my protocol?

---

## [Reply #2] sunlu (@jimmychou)
*Posted: 2024-12-10T08:43:26.495Z*

If you encounter a data definition error, it might be because a key pairing has been lost between the .med file and the .hsl file (or other supporting files required to make a method work). The best way to resolve this issue is to restore the method files from a backup, typically a package file that is exported during the programming process. Regular backups are highly recommended to avoid such issues and to be able to recover from problems that might occur in or outside of VENUS.

---

## [Reply #3] Claire Bryer (@ClaireB)
*Posted: 2024-12-10T10:24:24.949Z*

Not sure if it helps, but when I’ve got a checksum error before upon saving in Hamilton method editor, I’ve then opened the .hsl file separately (keeping Hamilton method editor open), and then it updates and becomes saveable?  
I’ve had this happen to me a few times. But always make an end of the day .pkg file as backup too.

---
