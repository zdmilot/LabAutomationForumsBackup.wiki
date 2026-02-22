# Simulating with autoload and step return values

- **Topic URL:** https://labautomation.io/t/simulating-with-autoload-and-step-return-values/4660
- **Topic ID:** 4660
- **Total Posts:** 6

---

## [Question #1] colin wehrhan (@cwehrhan)
*Posted: 2024-10-07T21:22:32.588Z*

Hi all,

I am loading tube racks with the autoload and then digesting the autoload step return values to see which tube barcodes are on the deck and at what positions. This works great when doing real runs, but obviously breaks in simulation.

I did this a while ago, but can’t remember if there is a built out library for this. I would like to fake the tube loading when running simulation, is there a library for generating step returns? Maybe there’s a better way?

Thanks,  
Colin

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-10-07T21:49:48.478Z*

Hi Colin,

I would not recommend trying to customize simulated step returns. I do not believe there is an existing library for this purpose, and it would be complex. That said, as long as you have sample tracking enabled then there are easy programmatic ways around this.

Linked below is a post that outlines various examples of barcode assignment and retrieval with minimal code changes needed to accommodate simulated runs.

![](images/4660_001_48.png)
[Using custom barcodes in simulation](https://labautomation.io/t/using-custom-barcodes-in-simulation/2137/3) [Hamilton (Venus)](/c/hamilton-venus/7)

> While the default barcode assignment for racks and positions during simulated ML\_STAR load steps cannot be overridden within the step, you can absolutely assign desired custom barcode data by overwriting the default barcode values after the step.
> For simulated runs, I typically add in a block of code right after a load step to assign simulated barcode data to the racks and positions of interest. These barcodes are typically read in from a file earlier on in the run and stored in an array. See t…

[@Stefan](/u/stefan) - the image URLs in the linked are from the old domain and I cannot edit the post due to its age. Would you mind restoring them if you have a quick second?

Thanks.

-Nick

---

## [Reply #3] colin wehrhan (@cwehrhan)
*Posted: 2024-10-07T22:16:02.554Z*

Dang, I am not using sample tracking turned on so I went with digesting the step return values. So my current iteration of code would not work with that.

Wondering if the cognex library might have this function in it, do you have a download of that library? I remember it can control the autoload and provide step return values as well.

---

## [Reply #4] Stefan Golas (@Stefan)
*Posted: 2024-10-07T22:38:29.571Z*

Images are restored (I think across the whole site)

---

## [Reply #5] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-10-07T22:47:58.969Z*

Hi Colin,

Is there a reason you can’t enable sample tracking? If you are actively using barcodes, I would strongly recommend turning this on and exploring some of the functionality it supports, as it makes processing plate and sample data (especially barcodes) much easier.

The Autoload library the Cognex library wraps around primarily uses firmware commands which have a completely different return data return structure than the VENUS load single step. There are no features that support generation of custom return strings for simulation. To proceed with this strategy would require a function that would only be called in simulation, which would need to dynamically create the intended simulated return strings to be passed into whatever you are using to parse the step data strings at live runtime.

If you are open to enabling sample tracking and exploring a different option, you may find the original suggestion more straightforward, but it is completely up to you.

Thanks.

-Nick

---

## [Reply #6] colin wehrhan (@cwehrhan)
*Posted: 2024-10-11T17:19:06.949Z*

Hi Nick,

I believe I tried sample tracking but ran into issues due to how we build our decks and add tubes to our racks. We build our decks at run time and to further the issue I add tubes to racks based on step returns, to allow for any tube any position. I will have to double check how it interacts with our current tooling.

Thanks,  
Colin

---
