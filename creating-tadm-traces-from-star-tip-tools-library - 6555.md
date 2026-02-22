# Creating TADM Traces from Star Tip Tools Library

- **Topic URL:** https://labautomation.io/t/creating-tadm-traces-from-star-tip-tools-library/6555
- **Topic ID:** 6555
- **Total Posts:** 2

---

## [Question #1] Daniel Leach (@Optimize)
*Posted: 2025-09-10T17:50:30.488Z*

I am working on a formulation application & am able to create pressure traces for the various aspirate & dispense steps from component tubes into a single prep tube

i need to mix the single prep tube and wanted to create a pressure curve for the mixing step - I have been using the PIP\_MixFromFixedHeight command

But using this does not appear to trigger pressure recordings,

is there a different approach I should use to mix & record the TADM pressure ?

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-09-10T18:47:00.214Z*

Hi [@Optimize](/u/optimize) ,

The PIP\_MixFromFixedHeight is unfortunately not compatible with TADM. TADM data can only be generated using the standard ML\_STAR Pipetting steps.

**Note:** pre/post mix steps of aspiration/dispense commands also do not generate TADM data. TADM recording begins at the actual pipetting step.

---
