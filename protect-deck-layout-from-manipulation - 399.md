# Protect deck layout from manipulation

- **Topic URL:** https://labautomation.io/t/protect-deck-layout-from-manipulation/399
- **Topic ID:** 399
- **Total Posts:** 9

---

## [Question #1] max (@max)
*Posted: 2022-09-19T11:03:13.939Z*

Hi there,  
We create methods that are supposed to run on numerous sites and instruments.  
is there an option to protect deck layout file from manipulation by the respective end-user?  
Best regards  
Max

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-19T13:03:50.845Z*

Hi Max,

VENUS includes two authentication systems with varying levels of access. I recommend using the OS Authentication where you can assign users to Windows groups with different access rights. The Lab Operator group cannot make edits to the method or system deck.

Please refer to section 2.4 of the [Programmer’s Manual](https://download.hamiltonsupport.com/wl/?id=bkSSGC0z3dWFRImAk1KAD6SDx6SCPPEL) and the [VENUS 21 CFR Part 11 Guide](https://download.hamiltonsupport.com/wl/?id=2XjfAxnQ8aStnd2pYJylgjUpgMO3xUJE) for more info.

---

## [Reply #3] max (@max)
*Posted: 2022-09-19T18:16:31.025Z*

Thanks Eric. Does there exist an option besides the user roles as local operators also have admin rights and could edit the deck? I heard that there are options to protect liquid classes or method files, respectively. Something similar for the deck files?

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-19T18:32:44.201Z*

There’s the file validation option, but that is also part of the overall function protection that is controlled by the user group level. I’m not sure of other options within the Hamilton software.

---

## [Reply #5] max (@max)
*Posted: 2022-09-20T01:53:06.911Z*

Thank you!

---

## [Reply #6] max (@max)
*Posted: 2022-09-20T07:10:09.954Z*

Eric, you mentioned a second authentication system besides the OS authentication. Can you give me more details on that?

---

## [Reply #7] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-20T11:44:00.897Z*

The second option is the Hamilton Authentication where you create users within the VENUS software as outlined in section 2.4 of the manual. This isn’t as commonly used as the OS Authentication as it is not 21 CFR part 11 compliant (no function for password renewal for example) and the users are not transferrable to other setups (meaning you’d have to create the users for each separate install of VENUS.

If you’re just interested in restricting the majority of users from modifying the deck layout, then you could use the Hamilton Authentication and just create 2 users - one assigned as a Lab Operator and the other as Lab Service (Admin). The Lab Operator login would not be able to edit methods or layouts.

---

## [Reply #8] max (@max)
*Posted: 2022-09-21T19:13:24.738Z*

Thanks!

---

## [Reply #9] Gareth Price (@Gareth)
*Posted: 2022-09-22T12:32:53.195Z*

Could you not just use windows perms + read only status on the .lay file?

---
