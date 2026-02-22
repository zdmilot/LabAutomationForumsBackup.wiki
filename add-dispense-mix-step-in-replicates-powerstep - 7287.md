# Add Dispense Mix step in Replicates PowerStep

- **Topic URL:** https://labautomation.io/t/add-dispense-mix-step-in-replicates-powerstep/7287
- **Topic ID:** 7287
- **Total Posts:** 2

---

## [Question #1] Christina (@Christina)
*Posted: 2026-02-11T18:53:35.107Z*

I am trying to add a mix step after dispense in the Replicates PowerStep. I already have it set to pick up a new tip for each replica but there is no option to mix like the aspirate or the dispense step in other PowerSteps. Am I missing something?

There is a mix step option with the Replicates Smart Step but alas, it does not interleave like the PowerStep.  

[![image](images/7287_001_7ee82778d89af5d02101bdc00e91b539ff188680_2_350x375.png)

image607×649 25 KB](images/7287_001_7ee82778d89af5d02101bdc00e91b539ff188680_2_350x375.png "image")

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2026-02-11T20:02:18.456Z*

Hi [@Christina](/u/christina) ,

It appears that you have not missed anything. The replicate Power Step does not support mixing on the dispense positions. Its original design, I believe is to replicate into empty plates as opposed to dilutions. It also supports multi-dispensing the target replicates which would also not allow mixing on the dispense.

---
