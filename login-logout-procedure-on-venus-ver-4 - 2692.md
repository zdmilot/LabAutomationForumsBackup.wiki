# Login/Logout procedure on Venus Ver 4

- **Topic URL:** https://labautomation.io/t/login-logout-procedure-on-venus-ver-4/2692
- **Topic ID:** 2692
- **Total Posts:** 4

---

## [Question #1] Alexx S (@alexx.exai)
*Posted: 2024-01-04T23:20:17.393Z*

We’re currently using the user authentication via the Hamilton Authentication system where each user has their own login. At the start of the day, the run control program will prompt the user to login, but doesn’t always request the user to login each time the program is reopened.  
Is there a way to manually log a user out or make the program ask the user to login each time the program is used? (aside from the change user selection)  
Thanks!

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-05T16:47:46.227Z*

Hi Alexx and welcome to the forum!

I don’t know offhand so we’ll have to look into this. The OS authentication is more commonly used and is the only option in more recent versions of VENUS (5 and 6). So, if you are considering upgrading at any point in the future, you may want to switch over to that instead.

If anyone else on the forum has any insight in the meantime, please share!

-Eric

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-05T18:32:04.983Z*

I heard back from my colleagues and it doesn’t sound like this is expected behavior. It tends to occur if the Hamilton Authentication settings have just been set up. Restarting the computer can resolve it and if the computer is not being power-cycled regularly, that could be a contributing factor.

To manually correct the issue, you can do the following:

- Open Task Manager (Ctrl + Shift + Esc)
- Open the Advanced View
- Search for Hamilton User Manager; highlight the process and select “End Task”.

[![image](images/2692_001_bc254a612ddd109d8169dcfb0a80689845627bf0_2_554x500.png)

image573×517 78.5 KB](images/2692_001_bc254a612ddd109d8169dcfb0a80689845627bf0_2_554x500.png "image")

Let us know if this helps!

---

## [Reply #4] Alexx S (@alexx.exai)
*Posted: 2024-01-05T18:55:42.239Z*

Thanks for the warm welcome Eric!  
Good to know about the shut down, that makes a lot of sense. We’ll implement this procedure and see how it improves. Thanks for the help!

---
