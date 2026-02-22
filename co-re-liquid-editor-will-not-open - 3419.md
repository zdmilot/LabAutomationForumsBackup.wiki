# CO-RE liquid editor will not open

- **Topic URL:** https://labautomation.io/t/co-re-liquid-editor-will-not-open/3419
- **Topic ID:** 3419
- **Total Posts:** 8

---

## [Question #1] Kate (@TechsupportCLS)
*Posted: 2024-04-11T20:33:33.390Z*

Hi,

I ran into a weird bug recently on a Hamilton with Venus 4 where the CO-RE liquid editor will not open. It displays an error that “Tip Type 45” is unavailable?

Has anyone else encountered or solved this?

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-04-11T20:48:21.855Z*

Hi [@TechsupportCLS](/u/techsupportcls) ,

It appears your system has imported a method that has a liquid class for slim tips with filter, but your configuration has not been set up for it.

Easy fix though. You will need to run the following installers:  
[300uL Filtered Slim Tips](https://download.hamiltonsupport.com/wl/?id=wu5uCYjvVCKBKb1VLVqWMbfTftxwlbtZ)  
[300uL Slim Tips](https://download.hamiltonsupport.com/wl/?id=QKnw0kM08eKzW2D63ZHGUwabqM149Wov)  
**Password:** Hamilton24

After installation the Liquid Class Editor should open up.

---

## [Reply #3] Kate (@TechsupportCLS)
*Posted: 2024-04-11T22:24:00.067Z*

Thank you so much!

Do you know if having this would affect existing methods? Or is it just an error with the editor?

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-04-11T22:38:47.097Z*

It won’t affect existing methods. It will address the error with the liquid editor which is looking for that tip type in the configuration but not finding it. The installer adds the tip type along with liquid classes.

---

## [Reply #5] bryank (@bryank)
*Posted: 2024-10-04T23:57:08.788Z*

Hello getting similar error starting liquid editor: Tip type with id ‘67’ not found (after importing tip manufacturer package). Using Venus 4.5. Any suggestions?

---

## [Reply #6] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-10-07T13:13:50.338Z*

Hi [@bryank](/u/bryank) ,

Tip type 67 is for 1mL 3.2 Wide Bore Tips with Filter which is not installed by default. Use the installer below to add the tip type to your config and correct the issue:

[All Wide Bore Tips Installer](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Labware%2FInstaller%20STAR%20-%20All%20Wide%20Bore%20Tips%20%28July%202023%29.zip&mode=grid&download=1)

---

## [Reply #7] bryank (@bryank)
*Posted: 2024-10-07T18:50:38.739Z*

Thank you I appreciate it

---

## [Reply #8] Leo-o333 (@leo-o333)
*Posted: 2025-03-04T20:53:30.859Z*

Thank you a ton! I ran into something similar

---
