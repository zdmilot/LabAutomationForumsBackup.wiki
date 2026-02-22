# Error When Teaching New Rack

- **Topic URL:** https://labautomation.io/t/error-when-teaching-new-rack/6397
- **Topic ID:** 6397
- **Total Posts:** 7

---

## [Question #1] InnerKK (@InnerKK)
*Posted: 2025-08-06T23:10:45.614Z*

Hey everyone,

So I’m trying to teach the STAR a new rack using the “Use Probe” feature in the Hamilton Labware Editor, and every time I click “Move Probe”, it throws an error telling me that the default waste for the CO-RE 96 Head is missing. If the labware editor is using the deck layout that is currently loaded on my method editor, this shouldn’t be a problem since the waste is definitely there. The “Move Probe” works if I do it from the method editor with the containers pre-loaded in it, I was just trying to measure the rack without the containers using the labware editor. Is there something I’m missing? Thanks!

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-08-07T13:37:15.158Z*

Hi [@InnerKK](/u/innerkk) ,

You receive that error whenever the deck layout is missing side waste that the MPH96/384 uses to eject tips. This position is also where the MPH will initialize so you will get that error immediately upon method start up, or in this case teaching.

[![image](images/6397_001_393ad2c00e09500fef06258a03217835e94ee2ed_2_690x423.png)

image928×569 79.6 KB](images/6397_001_393ad2c00e09500fef06258a03217835e94ee2ed_2_690x423.png "image")

Can you confirm how you are getting to the move to probe button? Is it by right clicking on the labware, selecting *Adjust Location…* then selecting *Move Probe…*?

[![image](images/6397_002_bbbe17f1a2b6511ef642a9eec67780c015e22065.png)

image462×392 42.9 KB](images/6397_002_bbbe17f1a2b6511ef642a9eec67780c015e22065.png "image")

[![image](images/6397_003_529d1d3848845ed6ee204b1f2ced2b77b7b5d036.png)

image629×334 18.8 KB](images/6397_003_529d1d3848845ed6ee204b1f2ced2b77b7b5d036.png "image")

---

## [Reply #3] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-08-07T14:11:47.476Z*

Hi [@InnerKK](/u/innerkk) ,

If you are using the move to probe option within the labware editor, same issue as before but the MPH waste needs to be added to the template deck.

[![image](images/6397_001_0deac987b6c802a3159386ab72ca97c09330e070.png)

image709×635 34 KB](images/6397_001_0deac987b6c802a3159386ab72ca97c09330e070.png "image")

Open the ML\_STAR2.tpl file in the *Hamilton\Config* folder.

[![image](images/6397_002_ed756b8fed81aff95b42ef4ff454d4957f086eff.png)

image517×438 21.1 KB](images/6397_002_ed756b8fed81aff95b42ef4ff454d4957f086eff.png "image")

Add the waste to the deck and then right click on the yellow area and select *Save As Template File…* Then overwrite the ML\_STAR2.tpl file.

[![image](images/6397_003_29e9a39ba8f4dd3a8559d92908b06af11627959c.png)

image1096×503 25.1 KB](images/6397_003_29e9a39ba8f4dd3a8559d92908b06af11627959c.png "image")

---

## [Reply #4] InnerKK (@InnerKK)
*Posted: 2025-08-07T16:55:06.544Z*

That was the problem, thanks Brandon!! I added the waste to the template file and now it works perfectly.

---

## [Reply #5] InnerKK (@InnerKK)
*Posted: 2025-08-07T18:15:32.844Z*

[@BrandonBare\_Hamilton](/u/brandonbare_hamilton) for measuring racks with the probe, is the front left hole of the plate considered A1 or H1?

---

## [Reply #6] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-08-07T18:44:16.653Z*

Hi [@InnerKK](/u/innerkk) ,

The front left hole would be H1. All of the measurements for row and column raster start with H1 for an 8x12 plate.

---

## [Reply #7] InnerKK (@InnerKK)
*Posted: 2025-08-07T18:56:58.754Z*

That’s what I did the first time around, but when I was done the plate image showed H1 being in the A1 position, and all the other rows were outside of the rack bounds. Then I switched it to A1 being the front left hole and now the plate image looks normal.

---
