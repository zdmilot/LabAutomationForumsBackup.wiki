# Import Worklist

- **Topic URL:** https://labautomation.io/t/import-worklist/2609
- **Topic ID:** 2609
- **Total Posts:** 11

---

## [Question #1] Oleksandr (@Oleksandr)
*Posted: 2023-12-13T09:19:40.610Z*

Hello! Is there any other ways to use Import Worklist without step “Load and Match”? We got few times error with load (Z -drive or something). We’re in process to fix this, just wonder

---

## [Reply #2] Brandon (@Brandon)
*Posted: 2023-12-13T18:29:46.469Z*

can you provide a screenshot of the actual error code?  
Was the error with the autoload or the pipetting channels?

---

## [Reply #3] Gareth Price (@Gareth)
*Posted: 2023-12-14T10:06:42.777Z*

Z-drive loss likely means that on-deck the channels have bumped into something the robot wasn’t expecting. As Brandon said, if you could show the full error that would be helpful.

Otherwise, you can just use the normal file open/read/close steps and iterate over the file handle manually. That’s what we do by default, to be honest.

---

## [Reply #4] Huajiang Wei (@Huajiang)
*Posted: 2023-12-14T11:12:11.866Z*

we did it many years ago. Any labware you want to use in worklist, should be added to Vector database by VectorDb\_Labware::LoadLabware (HSLVectorDbTracking.hsl), if there is barcode for labware, you have set its barcode by set labware barcode in data handling steps. Then all the labware and barocode can be stored in Vector database.

still you have to use “load and match” step, but with match only, there will be no loading. This was how we use worklist in STARlet with manual load.

---

## [Reply #5] Oleksandr (@Oleksandr)
*Posted: 2023-12-14T12:08:41.039Z*

Hello again! I’m a little confused the error. It’s Y drive. Here screenshot

![Erro](images/2609_001_205bf868f19ffd65e360e10211eebc071cf065f4.png)

---

## [Reply #6] Oleksandr (@Oleksandr)
*Posted: 2023-12-14T14:05:14.745Z*

Z drive also to

![Error_Z](images/2609_001_b3eb632df7f896a74a5ef085b4aca1ccfca5bf5c.png)

---

## [Reply #7] Brandon (@Brandon)
*Posted: 2023-12-14T18:32:23.316Z*

So i had this same issue before… Did someone try to lift or bump the carrier as it was being loaded?  
When the instrument is loading, does the carrier stop part way onto the deck?

To resolve this i ended up using the service software to re-initialize the Y-drive because restarting the instrument wasn’t working.

Specifically, for the autoload Y-Drive controller, there is a sliding bar that I dragged from one end to the other. The first couple times it said there was a Y0drive positional error, but after 3 or so movements across the range it seemed to have resolved and reset the positioning of the Y-Drive.

---

## [Reply #8] Brandon (@Brandon)
*Posted: 2023-12-14T18:33:34.579Z*

I believe this would be from the autoload gears moving up to move the carrier onto position to then spin and load a carrier.

---

## [Reply #9] Mykle (@NuggetScientific)
*Posted: 2023-12-18T04:13:27.457Z*

Chance it could be a Autoload calibraion needing adjustment. Not sure without more info.  
What are you trying to load?  
Did it work 2 weeks ago?

---

## [Reply #10] Oleksandr (@Oleksandr)
*Posted: 2023-12-21T15:06:26.939Z*

Could you explain more about it please?

---

## [Reply #11] Oleksandr (@Oleksandr)
*Posted: 2023-12-21T15:08:30.938Z*

We usually load 384-well plates, 96-well round-bottom plates, 96-well flat-bottom plates, reservoirs.  
Had this problem even 3 weeks ago

---
