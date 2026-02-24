# Kicking off a method in Run Control without pressing start

- **Topic URL:** https://labautomation.io/t/kicking-off-a-method-in-run-control-without-pressing-start/2305
- **Topic ID:** 2305
- **Total Posts:** 3

---

## [Question #1] Luke Witt (@LukeWitt)
*Posted: 2023-10-13T21:55:05.695Z*

This might be a super simple flag that I’m missing, but I’m playing around with building some custom tools and I’m interested in launching methods from the command line.

If I run

```
"C:\Program Files (x86)\HAMILTON\Bin\HxRun.exe" "C:\Program Files (x86)\HAMILTON\Methods\My-Method.hsl"
```

I can get Run Control to open with the Method loaded, but the user still needs to click the Start button to actually kick it off. Is there a way to get the method to run automatically as soon as it’s called from the command line?

---

## [Reply #2] Oliver Sanderson (@OliverSanderson)
*Posted: 2023-10-13T21:59:55.171Z*

Yep, the -r or -t flags:  

[![image](images/2305_001_7e77c1bcc1e12ec9309233a2a58f3d9940e85fc7.png)

image738×257 6.69 KB](images/2305_001_7e77c1bcc1e12ec9309233a2a58f3d9940e85fc7.png "image")

I *believe* this is also a feature of the new Venus 6 REST API.

---

## [Reply #3] Luke Witt (@LukeWitt)
*Posted: 2023-10-13T22:10:11.836Z*

Dang I’ve got Friday brain, shoulda known it’d be in the docs. Thanks Oliver!

---
