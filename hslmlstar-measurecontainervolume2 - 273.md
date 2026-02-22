# HSLMLSTAR::MeasureContainerVolume2

- **Topic URL:** https://labautomation.io/t/hslmlstar-measurecontainervolume2/273
- **Topic ID:** 273
- **Total Posts:** 23

---

## [Question #1] Samuel Mohler (@smohler)
*Posted: 2022-09-06T19:06:07.058Z*

Does anyone else have issue when trying to use this function? It seemed like a great tool to use when trying to validate labware, but I only seem to get negative volumes or really really small volumes when using it that are definitely way off a known volume I’ve placed in a known labware container

I use dry 300uL unfiltered tips when using the function btw.

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-06T19:34:04.859Z*

I’d have to do some digging to find an example of how best to use this function, but in the meantime, I wanted to highlight the [STAR Tools](https://download.hamiltonsupport.com/wl/?id=XoCJWguPY7b9izjKUO524jQ2iRIu7Hbd) suite of libraries. If you import the demo pkg, you’ll have access to several submethod libraries for more comprehensive channels, pipetting, tips, and MPH functions. The Pipetting Tools smt includes a Find Liquid Level and Calculate Volume for Height command that should work out for you.

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-06T20:58:34.030Z*

Ok, I now remember that prior to the STAR Tools functions, instead of using the MeasureContainerVolume2 function (likely because I ran into similar issues), my approach was to use the step return to get the liquid level found, calculate the height of the liquid in the container and then feed that into the HSLDevComputeContainerVolume function. See [this link](https://download.hamiltonsupport.com/wl/?id=lEN0yVgbDJmVQ8uKRseYmnA9adJBvknN) for an example method. My apologies, this was written before we had a proper variable naming convention.

The STAR Tools function is much more straightforward though.

Generally speaking, the volume estimates are typically going to underestimate the volume for a variety of reasons (meniscus of the liquid, labware definition, etc.). For better volume estimates, avoid using a “v-cone base segment” in your container definition as the calculation for geometry is not correct and will underestimate the volume. Replace it with a “v-cone” with a smaller lower internal diameter.

---

## [Reply #4] Brad  M. (@Brad)
*Posted: 2022-09-06T21:49:14.852Z*

IIRC this is how I implemented this last year. We didn’t need a very accurate number so this got us very close and then we applied a correction.

---

## [Reply #5] Me (@luisvillaautomata)
*Posted: 2022-09-06T22:26:20.496Z*

Definitely, or use that inaccurate number as the baseline if it’s not critical check but more of a metric to help troubleshooting

---

## [Reply #6] Samuel Mohler (@smohler)
*Posted: 2022-09-06T22:39:46.170Z*

I’m only trying to quick verify without 0.5uL. I didn’t know this STAR Tools Demo pack though, thanks [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton).

Anyone wanna upload their labware test programs?

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) what is this download share link tooling you are using???

---

## [Reply #7] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-06T23:09:30.464Z*

In response to requests on the [Library Downloads](https://forums.pylabrobot.org/t/library-downloads/40/8) thread, I set up a folder on Hamilton’s Resource Center to compile and organize the materials I’ve been sharing on this site.

See [this link](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2)  for the shared folder I put together. Anything with Hamilton as a prefix are folders containing content from Hamilton.

I also created a [User Created Content folder](https://download.hamiltonsupport.com/wl/?id=SHSacPZ57a4frXKDKAY8F3UxVB7E8h3j)  where anyone can upload files, but I would understand if such content would be better hosted on this site instead.

---

## [Reply #8] Samuel Mohler (@smohler)
*Posted: 2022-09-06T23:16:12.163Z*

Right but The URL says “[https://download.hamiltonsupport.com/wl/…“](https://download.hamiltonsupport.com/wl/%E2%80%A6%E2%80%9C)

If I or someone else here wanted to set up a share site like this how could we mimic your easy access download website?

As of now we love how much actual code and downloads you are sharing but how can we enable, Biomek, Lynx, Janus, PE, Fluent, etc Automators to do the same with helpful tools they’ve made?

---

## [Reply #9] Stefan Golas (@Stefan)
*Posted: 2022-09-06T23:47:54.103Z*

I’d love to get all resources like labware, libraries, and methods hosted on a server and accessible through a command line tool with managed dependencies and I plan to start working on that as soon I am done with the PyLabRobot paper.

---

## [Reply #10] Ben (@ben)
*Posted: 2022-09-07T00:32:03.846Z*

Want help? For starters we could host files on [ipfs](https://ipfs.io/) & add a link aggregator wiki to the forum

---

## [Reply #11] Stefan Golas (@Stefan)
*Posted: 2022-09-07T00:38:57.707Z*

Yeah, if anyone wants to host relevant files on a server I can basically treat these servers the same way mirrors are treated in conda or apt-get

---

## [Reply #12] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-07T01:08:36.623Z*

Hi all, the use of the Hamilton file repository was only meant as an interim solution in lieu of an alternative. As soon as you set something up, I’d be happy to transfer the files from Hamilton there instead. I agree that having one place for users to go to would be the most convenient.

---

## [Reply #13] Samuel Mohler (@smohler)
*Posted: 2022-09-07T02:27:50.025Z*

What does this look like set up? When someone wants to share something do they need to know how to use the ifps or [@Stefan](/u/stefan) can it be some sort of button set up in the tool bar?

---

## [Reply #14] LordNorm (@LordNorm)
*Posted: 2022-09-07T14:33:57.780Z*

What I’ve been trying to do is have the robot return what it “thinks” the volume in the container is when using cLLD and it throws an insufficient volume error. You could then gate the error handling in a more logical way (e.g. if the volume to be aspirated were 100 uL, and you know there’s a underestimation of roughly 20 uL, any error thrown when the return value is >80 uL would result in aspirating from bottom, where <80 would be an actual error dialog where the user needs to refill and repeat or exclude and go to the next sample).

The trouble is getting the calculated volume from the aspiration step and not a separate command. This volume is clearly stored somewhere, wondering if there’s a library or firmware command to get to it. I’ve used this measure volume library before but it can really slow the method down to try and do this in every well of a plate.

---

## [Reply #15] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-07T14:43:36.234Z*

That’s because the “volume check” during an LLD step is checking the found height and comparing it to the distance that it must travel. If the found height is less than the distance it needs to move during the aspirate step, then it flags an insufficient liquid error. If you use the step return on the aspirate, you would only get a return of heights.

You’d need a separate function such as the DevComputeContainervolume from the HSLDev library (shown in the example method I shared above). Given some of the inherent limitations in the Hamilton labware editor, you could only get an estimate of the volume so if that isn’t accurate enough for your purposes, there are other options. For example, with the returned height, you could compare the value to a separate lookup table where you have a list of heights and known volume for each height that you measured.

---

## [Reply #16] LordNorm (@LordNorm)
*Posted: 2022-09-07T14:55:06.005Z*

Ah good call. I could make a submethod library that feeds in that returned height along with the labware ID and outputs estimated volume. Not sure how quick this would be but definitely doable.

---

## [Reply #17] Samuel Mohler (@smohler)
*Posted: 2022-09-07T14:57:09.536Z*

Better have solid qualification and testing done on that labware definition though since all those calculation are assumed in that .ctr file.

---

## [Reply #18] LordNorm (@LordNorm)
*Posted: 2022-09-07T15:04:04.965Z*

Hence the need for a peer validated labware DB!!!

But on that note, [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) how are labware files validated when they come from Hamilton? I’ve received a few labware files from our apps person and while most of the time they work perfectly, every so often we’ll get one that just isn’t working with cLLD well, likely do the the container geometry being off. Can you share the protocol Hamilton follows for validating a labware file?

---

## [Reply #19] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-09-07T15:13:14.928Z*

I don’t have a copy of our software team’s internal procedure for validating or including labware in a software release. For the applications support team, they get training on the labware editor and they modify existing labware or define new labware as needed for their specific project. As is the case with creating/modifying liquid classes, there may not be the need or opportunity to completely vet each parameter for the definition itself - for example, the system someone is working on may not have a gripper so the external segment geometry wasn’t defined. In other words, the definition may not be applicable or transferable to other setups.

---

## [Reply #20] LordNorm (@LordNorm)
*Posted: 2022-09-07T15:47:42.039Z*

awesome, appreciate the insight!

---

## [Reply #21] max (@max)
*Posted: 2022-09-08T03:30:07.472Z*

Especially for containers with a complex shape, it would be easiest to use a look-up table (of course, you can also have the table generated automatically by repeatedly aspirating a certain volume, measuring the height using cLLD, etc., but bear in mind that deviations will then add up, such as overaspiration, which will lead to a shift in the calibration curve).

---

## [Reply #22] Myrto (@TheodoraMyrtoNYC)
*Posted: 2025-10-23T15:59:55.281Z*

Hi [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton), I was wondering if anyone has developed something similar using the step return to get liquid level height and convert that to volume for tilted vials when measuring the height on the side of the vial that has more volume

---

## [Reply #23] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-10-23T17:18:58.127Z*

I am not aware of a function to calculate the volume in a tilted well. My recommendation would be to create a lookup table in an external file or build array of heights that correlate to volumes. In the method, you return the height, check the lookup table, and return the volume.

---
