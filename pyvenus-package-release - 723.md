# pyVenus package release

- **Topic URL:** https://labautomation.io/t/pyvenus-package-release/723
- **Topic ID:** 723
- **Total Posts:** 6

---

## [Question #1] Benjamin Wohl (@benjaminwohl)
*Posted: 2022-11-11T22:39:28.963Z*

Hi everybody,

I am happy to share that I have just released the pyVenus package.

The basic functionality behind pyVenus is that you can build a deck layout and submethod libraries in Venus and then treat both as if they are native Python classes in your Python programs.

[![image](images/723_001_81b70a8346d23f792d5bc49fdb6908afec39f66b_2_690x169.jpeg)

image1352×332 89.2 KB](images/723_001_81b70a8346d23f792d5bc49fdb6908afec39f66b_2_690x169.jpeg "image")

I believe this gives you the best synergy between both platforms:

- You can use Venus for it’s core functionality and strengths, which boils down to defining steps related to controlling your Hamilton robot (i.e. define deck layout, pipetting & transport steps, device drivers)
- While using Python for building up your methods logic and data handling

One of the big advantages with this approach is that you retain access to the multitude of device drivers that exist in the Venus world. Simply wrap any driver in a submethod library (if there isn’t one already) and it becomes callable from Python.

Sounds interesting? Read more on how it works and how to get started:

[github.com](https://github.com/sniprbiome/pyVenus)

![](images/723_002_f0aebdc11391a1ea40227c86fbe7bdd35a6802f5_2_690x344.png)

### [GitHub - sniprbiome/PyVenus: A python interface to the Venus environment, used...](https://github.com/sniprbiome/pyVenus)

A python interface to the Venus environment, used to program Hamilton liquid handlers

---

## [Reply #2] Gareth Price (@Gareth)
*Posted: 2022-11-14T10:42:21.675Z*

Very cool. I like the idea of leaving Venus to do the bit its good at, and using Python to do the bits its good at.  
Are python tests planned? I appreciate its early stages.

---

## [Reply #3] Me (@luisvillaautomata)
*Posted: 2022-11-14T23:51:41.367Z*

Useful in CLIA environments!

---

## [Reply #4] Benjamin Wohl (@benjaminwohl)
*Posted: 2022-11-18T07:53:13.467Z*

I agree python tests would be useful, but haven’t looked into it

---

## [Reply #5] Benjamin Wohl (@benjaminwohl)
*Posted: 2022-12-15T09:06:06.616Z*

Some news and further developments:

- you can now install pyvenus directly via pip
- pyvenus is now compatible with python 3.8 which should also make it windows 7 compatible
- some general stability and usability improvements were made
- I have implemented some new features to help track changes in the files produced by Venus using VCS (e.g. git). This includes the deck layout, submethod libraries, and liquid classes

---

## [Reply #6] Bradley Bare (@BirdBare)
*Posted: 2023-03-25T17:24:32.375Z*

This is super cool! I will definitely be digging into this code. Thanks for the amazing work!

---
