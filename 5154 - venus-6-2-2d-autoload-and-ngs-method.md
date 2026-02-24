# Venus 6.2 : 2D autoload and NGS method

- **Topic URL:** https://labautomation.io/t/venus-6-2-2d-autoload-and-ngs-method/5154
- **Topic ID:** 5154
- **Total Posts:** 4

---

## [Question #1] Pascal Houtzager (@Pascal)
*Posted: 2024-11-26T10:56:58.389Z*

Good morning everybody,

I am currently implementing one of my newest methods on a new generation NGSStar but I am running into an issue with 1 carrier and 1 carrier only…

It’s the infamous PLT\_Stacker\_L4ST (In other words, the spikey thing)

Basically below snippet of the tracefile shows what I am seeing.

[![Untitled](images/5154_001_6ceac2f13ec07874c903eb9c071dc1bf9ad5f100.png)

Untitled1881×328 21.9 KB](images/5154_001_6ceac2f13ec07874c903eb9c071dc1bf9ad5f100.png "Untitled")

The issue here is that I already defined in my Labware property for the carrier that it should not read the barcode MlStarNoReadBarcode from 0 → 1

Every other carrier works and doesn’t show any issue with the 2D autoload we have, it’s only this carrier.

I bet it’s something simple ![:smiley:](https://labautomation.io/images/emoji/twitter/smiley.png?v=12 ":smiley:")

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-11-26T14:50:09.749Z*

Hi [@Pascal](/u/pascal) ,

Can you try changing the property **MlStarCarCountOfBCPos** from **4** to **0**?

[![image](images/5154_001_35a53eb00156ce0d69384b8a158e5c8b1f4b1220.png)

image918×667 32.9 KB](images/5154_001_35a53eb00156ce0d69384b8a158e5c8b1f4b1220.png "image")

---

## [Reply #3] Pascal Houtzager (@Pascal)
*Posted: 2024-11-26T15:43:53.026Z*

Yep, told you it was simple.

Did i miss this in the manual?

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-11-26T16:27:08.784Z*

Hi [@Pascal](/u/pascal) ,

I don’t believe so. I think this error is specific to this stacker carrier and how the WOI for the 2D autoload is set. Since you aren’t scanning barcodes, changing the number of positions to 0 in the properties skips the logic for setting the WOI altogether which prevents the error you are seeing.

Setting **MlStarNoReadBarcode** to 0 accomplishes the same thing, but the WOI still gets set in the background which leads to the error as there is a range issue for this particular carrier.

Using **MlStarNoReadBarcode** on a standard carrier should still work as expected.

We are working to prevent this error from happening in future releases, but this workaround has been getting past the issue.

---
