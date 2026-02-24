# Liquid Class Optimization

- **Topic URL:** https://labautomation.io/t/liquid-class-optimization/135
- **Topic ID:** 135
- **Total Posts:** 31

---

## [Question #1] max (@max)
*Posted: 2022-08-25T03:47:55.156Z*

Liquid class optimization can be time-consuming and annoying, especially if you have many different demanding liquids (high variance of vapour pressures, volumes, viscosities,…).

I wondered what’s your tips and tricks for liquid class optimization to ensure good precision and accuracy and high robustness but also avoid drop formation or even dripping while increasing pipetting speed?

How do you usually proceeed to develop a new liquid class from scratch?

Which ones are the key parameters of liquid classes?

Can liquid classes be generated automatically or can liquid class parameters be edited by a script or software to automatically test a bunch of parameters over night (e.g. with automated gravimetric detection) to optimize precision and accuracy of the pipetting step?

Has anyone ever used a DoE approach for that?

I’m curious about your experiences…  
Cheers  
Max

---

## [Reply #2] Sandor (@Sandor)
*Posted: 2022-08-25T09:51:57.299Z*

I’m also curious about what people do. I’m sure a DoE approach would be possible. You could use three responses using gravimetry such as: (1) mass of the droplets after holding the pipet still above some plate that is weighted and (2) pipetting accuracy and (3) pipetting precision. Maybe depending on the fluid viscosity and other liquid characteristics you can pick individual factor ranges. You would need a separate model that gives you a good guess of what ranges are needed. A such protocol for automatically generating liquid classes would optimally just require a few user query parameters such as “estimated viscosity”, “estimated volatility”, “concentration”, etc.  
What I dislike about Venus 5 though is that you cannot edit the liquid class parameters dynamically. You can only work with pre-generated liquid classes that can be dynamically mapped to your pipetting steps though. They should definitely implement that.

---

## [Reply #3] Kyle Cook - www.GeNovu.com (@KyleCook_GeNovu)
*Posted: 2022-08-25T20:50:44.631Z*

You can modify liquid classes at run-time. It is not obvious but the liquid class parameters are in a database so running SQL scripts to modify those parameters works.

Hamilton did have a method they used with their integrated Balance to do what you are describing about walk-away liquid class optimization. This was 5-6 years ago and I don’t know how good it was but it would just repeat pipetting steps, measure, and then adjust the liquid class and repeat.

Most of our clients use ARTEL or hand pipette qualification of their liquid transfers.

---

## [Reply #4] Stefan Golas (@Stefan)
*Posted: 2022-08-25T22:55:52.812Z*

Has anyone ever done gravimetric calibration with a digital scale? This seems a lot cheaper than Artel dye based stuff and could be totally closed loop

---

## [Reply #5] Kyle Cook - www.GeNovu.com (@KyleCook_GeNovu)
*Posted: 2022-08-25T23:13:56.227Z*

Yes Hamilton service engineers usually have a Mettler Toledo balance that has data accessible through Venus. You can reach out to your Hamilton rep about borrowing it for liquid class testing or buying one from Hamilton.

---

## [Reply #6] Me (@luisvillaautomata)
*Posted: 2022-08-26T01:23:26.572Z*

This is true, you can actually modify liquid class parameters at run time on Hamilton which is clutch if you hate your data.

On a Tecan (Fluent) I believe you can also adjust accuracy dynamically but it’s not widely utilized. I can’t speak for other instrument types.

---

## [Reply #7] max (@max)
*Posted: 2022-08-26T03:59:13.249Z*

Thanks for the helpful answers. I personally do not have that much experience with SQL, is there anything to keep in mind when trying to modify the liquid class?

We currently do use a balance to measure the analytical performance of the steps, but to unleash the full power of this approach we definitely had to do it in a fully automated loop. Manually varying the pipetting parameters is a mess. I think to automate it could also be helpful for generating a robust data set through repetition and variation to be able to apply statistical methods for data evaluation.

In general I am happy with the gravimetric approach: you receive a direct response, also resolution of a proper balance is good enough. Most balances can be connected via USB or RS232. But they are quite expensive, the said Mettler Toledo is >10k€.

---

## [Reply #8] Kobi Felton (@marcosfelt)
*Posted: 2022-08-26T15:09:02.197Z*

We use Bayesian optimization in our lab quite often for these types of problems, and I’ve seen other labs use it for optimizing HPLC methods. So, I think BO would work for optimizing liquid classes.

I’ve got a package called [Summit](https://github.com/sustainable-processes/summit) that makes BO quite easy to use, especially when you have multiple objectives. Would be happy to create a quick script in python if someone wanted it.

---

## [Reply #9] Cole Yancey (@cyancey)
*Posted: 2022-08-26T16:59:23.257Z*

In my experience, 90% of the time the default liquid classes (in Venus) are pretty darn good. As long as you’ve got the correct liquid type selected.

If you find that it’s off, there are a few way to check your pipetting. Gravimetrically (like what’s already been mentioned), colorimetric testing, you could even just check it with your manual pipettes or eye test. Really depends on the level of precision and accuracy that you need.

---

## [Reply #10] sam@tbd.fyi (@SamStoney)
*Posted: 2022-08-27T00:10:17.594Z*

At my work, we (Festo) benchmark *everything* using calibrated scales. It is the gold standard. The drawbacks are you can’t test multi dispenses, and proper scales are ~$12k with another 1-2k per year in calibration and maintenance costs. Artel has the big plus over gravimetric calibration in that they can of read/test entire plates. There are other ways too, but Artel has managed to become the standard, IMO.

---

## [Reply #11] Me (@luisvillaautomata)
*Posted: 2022-08-27T03:15:29.856Z*

Artel is pretty expensive. They’ve also lobbied extensively to set the standards I believe.

They’re also raising their prices…

---

## [Reply #12] Stefan Golas (@Stefan)
*Posted: 2022-08-27T04:23:55.806Z*

Is there any reason that food dye plus a plate reader wouldnt work just like an Artel? As long as the formulation is very consistent for a dye that seems like it would provide very similar results

---

## [Reply #13] Me (@luisvillaautomata)
*Posted: 2022-08-27T04:54:10.607Z*

There’s definitely room for an alternative and the answer is no. There are known dyes that can work comparably to what they provide. The problem is that for certain lab environments they meet regulatory requirements.

Prior to ARTEL adoption, you could kind of get away with Tetrazine and a Spectramax.

---

## [Reply #14] Dan Lord (@DanLord)
*Posted: 2022-08-27T09:47:51.397Z*

Synthace have done DoE liquid class optimisation with their software. Really smart way to do it if you have the capability

---

## [Reply #15] Pete Werner (@Pete)
*Posted: 2022-08-28T15:32:12.676Z*

These guys might be able to provide an alternative to Artel if you need somthing more than food coloring:

![](images/135_001_8d4dbdd6815520ba5779da59db868e408dad4db1.png)
[Automation Trainer](https://www.automationtrainer.com/)

### [Automation Trainer - Lab Automation and Informatics Training](https://www.automationtrainer.com/)

Helping you effectively use automation to achieve Compliance, Regulations, Standards, Policies, Validation, QA/QC, Optimization, Best Practices, Business Processes and More...

---

## [Reply #16] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-08-29T13:55:24.640Z*

Hi all,

As others have alluded to on the thread, while Hamilton provides tools to measure liquid transfers, we do not offer a fully automated liquid class development solution. I agree that this would be beneficial for our internal support teams and our customers.

See below for solutions Hamilton currently provides for additional liquid class development and verification:

- [Liquid Verification Kit (LVK)](https://download.hamiltonsupport.com/wl/?id=qQEy0GriajdsGfk2PZpHJaArZChW6Vja) - gravimetric approach using the same balance as Hamilton’s field service. Includes deck hardware and a GUI with VENUS method to develop and verify liquid transfers.
- Hamilton Artel Verification Kit - this is in progress. Hamilton and Artel are collaborating on a standardized method and optimized liquid classes to use the Artel MVS to assess performance of the Hamilton STAR or VANTAGE liquid handlers. We’re in the middle of compiling performance data across multiple sites before formal launch.

In regards to general guidance on liquid handling on our platforms, please see [this link](https://download.hamiltonsupport.com/wl/?id=yo2vX3DFasVaHntWykak8mdIMQlbvWF3) for the Liquid Handling Reference Guide. The guide provides an overview of common liquid properties, how to account for such properties from a hardware and software standpoint, how to monitor transfers for exception, and finally, how to verify liquid transfers. That last section goes into more detail about dye based and gravimetric approaches including the pros/cons of each. As an aside, after working and learning more about the Artel MVS during our recent collaboration, this section could likely use some updates/corrections.

I hope you find this information to be helpful!

Thank you!

-Eric

---

## [Reply #17] Stefan Golas (@Stefan)
*Posted: 2022-08-29T15:04:56.008Z*

Always love to hear from Hamilton folks themselves! Thanks so much for sharing this. I’d also massively appreciate any encouragement to other Hamilton employees to share their expertise here as it is very highly valued by the community.

---

## [Reply #18] max (@max)
*Posted: 2022-08-29T16:06:43.891Z*

Thank you for the valuable input. I appreciate your contribution very much. Does Hamilton also follow the approach of optimizing liquid classes by DoE strategy?  
What’s your opinion on dynamic editing of liquid classes via SQL access to automatically (gravimetrically) test variations of the liquid class parameters, as described earlier here? Do there exist appropriate Hamilton libraries to do that?

---

## [Reply #19] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-08-29T18:58:49.261Z*

Hi Max,

When we develop liquid classes in the field, we’re not following a DoE strategy - typically, we’re selecting a default liquid class from a liquid type that is similar and making incremental adjustments to the parameters to achieve good precision and then adjusting the correction for trueness. Adjustment to which parameters depends on visual observations and measurements with a balance - for example, if there are hanging droplets, then adjust the air transport volume. Often, we may only be interested in a particular volume for a specific application so we may not spend the time checking and optimizing at other volumes for the selected tip type.

For our internal LH development team in Switzerland, I would have to follow up and confirm their process, but I am guessing that it would be somewhat similar to what we do in the field. I will inquire!

As for adjusting the values, for the Liquid Verification Kit (LVK) process, it simply pauses after each cycle of transfers and allows you to open the LC database and make the changes directly in that and then resume (best to make changes to LC settings when paused!).

We do have an hsl library for modifying liquid class values during a method run though which you can download [here](https://download.hamiltonsupport.com/wl/?id=z9m144Gi60XeKS4CPZCCySUDVILDiZ6i). With this library, I have not had the need to use SQL to update/modify values in the LC database file. This is a custom library, so any feedback on performance is welcome!

-Eric

---

## [Reply #20] Kris  (@Kadams)
*Posted: 2022-08-29T23:51:11.023Z*

I think DoE is a bit of overkill for most liquid class development situations.  
I will generally adjust for precision and clean dispenses then for accuracy. I like tartrazine powder into the liquid to be optimized. For accuracy compare to a manually prepared standard curve.

---

## [Reply #21] Stefan Golas (@Stefan)
*Posted: 2022-08-30T00:36:51.348Z*

Is it remotely possible to use Hamiltons TADM readings for liquid class calibration?

---

## [Reply #22] Kyle Cook - www.GeNovu.com (@KyleCook_GeNovu)
*Posted: 2022-08-30T01:03:52.551Z*

TADM could be useful for precision assessment of your liquid class and pipetting parameters and then tuning consistency of transfers. Mainly checking to see if you are having issues pulling air or liquid when you don’t expect it. I don’t think it would be at all helpful for accuracy tuning.

[![image](images/135_001_145dedf21c9cc74ed60d904d0dc88e7c66bd1c63_2_690x482.jpeg)

image1745×1219 149 KB](images/135_001_145dedf21c9cc74ed60d904d0dc88e7c66bd1c63_2_690x482.jpeg "image")

---

## [Reply #23] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-08-30T14:29:29.701Z*

Hamilton has a tool called [Dynamic Liquid Classification](https://download.hamiltonsupport.com/wl/?id=PvOw6LtMeToDNfzqxpdqU5Hda4n9XGY1) that uses TADM data to compare an unknown liquid transfer to a collection of known transfers. Unfortunately, as I understand it, there is a patent on this methodology that prevents us from selling it stateside.

---

## [Reply #24] Jason Evans (@J_Evans)
*Posted: 2022-09-01T02:15:01.329Z*

There are good tips here to optimizing liquid classes in-run. In addition to this, here is my gravimetric method:

1.) Reach out to Hamilton to see if they already have a liquid class! If not…

2.) Start with a liquid class similar to the target liquid. Define what you want to do. Dispense jet empty, part volume? What kind of tips? What is the pipetting range?

3.) Perform all testing with the intended labware. Intended tips, reservoirs… To mimic a 96-well dispense plate I will often use 2D matrix racks loaded with 2D matrix tubes. These are easy to weigh and closely mimic most dispense plates.

4.) I’ll use two channels and perform 2-3 transfers at the high volume. I look for…

-Droplets. Do they form immediately when leaving the vessel? If yes, I’ll consider adding an air gap. If they form during transport to the dispense vessel and the liquid is volatile, I’ll consider using anti-droplet control.

-Accuracy. If close, I’ll move to the next step. If no, I’ll start by adjusting aspiration and dispense speed, and then move to other parameters.

5.) Still using two channels, perform 2-3 transfers at the medium and then low volume range. Again my focus is rough adjustment to eliminate unwanted behavior and dial in accuracy.

6.) Begin fine adjustment. Set up a program to dispense the volumes that will make up the calibration curve. E.g. using four 1000 uL channels with 1000 uL tips, dispense 50 uL twice. Loop 6 times, each loop add 190 uL to the transfer volume. 48+ gravimetric measurements will be monotonous. Keep in mind that while you have 8 replicates of each volume, there could be variation between pipetting channels. Once things appear dialed in…

7.) Liquid class validation. Run the fine adjustment but with a minimum of three transfers at each volume. Generate accuracy and precision data. If in a regulated environment, I suggest saving this data in a controlled form.

I find this takes ~2 hours to set up and perform for each tip and each dispense type. Subsequent liquid classes take ~1 hour. Some other suggestions:

-Liquid classes for the single-channel head often but not always translate to the 96-channel head with minimal modification.

-Using 2D matrix racks and tubes saves much time when gravimetrically weighing individual replicates.

-There are faster ways to optimizing liquid classes, but even in my lab where we use a wide variety of solvents I only perform liquid class development ~5 times per year.

-The Artel MVS is a great verification tool. Can be a bit costly. I think it is a must have when you have many systems. As a liquid class development tool though… I work with a lot of organic solvents that are not necessarily dye friendly. Just something to keep in mind if you consider purchasing one solely for liquid class development.

---

## [Reply #25] Lauren (@lgoeser)
*Posted: 2022-10-17T20:09:03.583Z*

Hello, I wanted to know if anyone could recommend a good dye to use for testing liquid dispenses. My primary solvent is DMSO, so I need a dye for that, and in the future I will need a dye that will work with water as well. These plates would be analyzed using a Spectramax (or a similar plate reader).

Does anyone have any experience using DMSO with a plate reader? I know that most plate readers and their specialized plates are meant for use with aqueous solutions, so I’m anticipating that DMSO may cause problems. If you have any recommendations for how to address these issues I would appreciate it. Thank you!

---

## [Reply #26] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2022-10-17T21:53:16.805Z*

Artel has DMSO specific QualAssure Solutions to go along with their more standard aqueous offerings.

[![image](images/135_001_f2364c8e1754c0cc2121932a57946e1f8e488689.png)

image765×277 4.95 KB](images/135_001_f2364c8e1754c0cc2121932a57946e1f8e488689.png "image")

---

## [Reply #27] Michael Vuke (@Michael_Vuke)
*Posted: 2022-10-19T12:00:46.264Z*

I don’t have any technical details to build on what [@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) already said, but when I’m advising folks on building liquid classes on the PREP, we always start with the closest existing liquid class and modify from there.

With the PREP it is running a different software/UI though, so you aren’t able to do a true “from scratch” liquid class, so take that with a grain of salt–I bring it up just to speak to the general philosophy we tend to use for this.

---

## [Reply #28] Dan Lord (@DanLord)
*Posted: 2022-10-19T13:44:11.895Z*

That is a great idea using Matrix or similar tubes (there are cheaper, non-barcoded versions) for weighing individual “wells” when working with multichannel pipettes.

---

## [Reply #29] max (@max)
*Posted: 2022-10-20T15:27:44.000Z*

A very simple approach:  
We found that Eppendorf like 0.5 ml tubes fit very well into cavities of most 96 well plates to mimic a target cavity of the plate but to be weighed individually

---

## [Reply #30] partyparrot (@partyparrot)
*Posted: 2024-08-12T20:11:59.549Z*

Any updates on this tool in 2024? Is it being used/sold in the US?

---

## [Reply #31] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-08-13T14:03:42.794Z*

It is not available for sale in the US.

---
