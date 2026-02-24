# Query labware visibility based on labwareId not sequence

- **Topic URL:** https://labautomation.io/t/query-labware-visibility-based-on-labwareid-not-sequence/6480
- **Topic ID:** 6480
- **Total Posts:** 5

---

## [Question #1] Philip Thatcher (@pthatcher)
*Posted: 2025-08-22T04:06:16.273Z*

I’m trying to get carrier/template visibility at runtime. Unfortunately since HSLLabwareStateLib::GetLabwareVisibility requires a sequence and cannot accept a labwareId, I have to query the labware on the carrier, then use the default sequence of the first labware on the carrier to get the visibility of the carrier. This seems a bit roundabout so I was wondering if there was a more direct way to query carrier visibility directly. Thanks in advance!  

[![image](images/6480_001_44e9fe04cf00d9d190a537eaca05804f919c38c4.png)

image717×472 34.6 KB](images/6480_001_44e9fe04cf00d9d190a537eaca05804f919c38c4.png "image")

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-08-22T16:21:02.654Z*

Hi [@pthatcher](/u/pthatcher) ,

Here is the logic that can be used to query that value. I would recommend making a local submethod and putting in the following hsl code to query it. This will return the labware visibility for both racks and templates.

[![image](images/6480_001_1f3aa22af80ebedc7709d96f5c2014dc1e8f4ba1_2_690x276.png)

image1258×505 28.8 KB](images/6480_001_1f3aa22af80ebedc7709d96f5c2014dc1e8f4ba1_2_690x276.png "image")

```
{
object objRackDataParams;
object objDecklayout;
object objLabware;
object objEditLabware6;

objRackDataParams.CreateObject("HXPARAMSLib.HxPars");
objDecklayout = ML_STAR.GetDeckLayoutObject();
objLabware = objDecklayout.Labware(i_str_LabID);

objLabware.GetObject("IEditLabware6", objEditLabware6);

int_LabwareVisibility = objEditLabware6.Visible();

objRackDataParams.ReleaseObject();
objDecklayout.ReleaseObject();
objLabware.ReleaseObject();
objEditLabware6.ReleaseObject();
}
```

[![image](images/6480_002_b32d7ed3664b71036c84f182703a2aa067959d81.png)

image599×430 33.5 KB](images/6480_002_b32d7ed3664b71036c84f182703a2aa067959d81.png "image")

```
2025-08-22 12:18:07.618 SYSTEM : Start method - complete; 
2025-08-22 12:18:07.621 SYSTEM : Execute method - start; Method file C:\Program Files (x86)\HAMILTON\Methods\Test\Get Labware Visibility\GetLabwareVisibility.hsl
2025-08-22 12:18:07.671 USER : Trace - complete;      Labware:  PLT_CAR_L5AC_A00_0001 - 1
2025-08-22 12:18:07.672 USER : Trace - complete;      Labware:  PLT_CAR_L5AC_A00_0002 - 0
2025-08-22 12:18:07.673 USER : Trace - complete;      Labware:  PCR_96_0001 - 1
2025-08-22 12:18:07.674 USER : Trace - complete;      Labware:  PCR_96_0002 - 0
2025-08-22 12:18:07.682 SYSTEM : Execute method - complete; 
2025-08-22 12:18:07.693 SYSTEM : End method - start;
```

---

## [Reply #3] Philip Thatcher (@pthatcher)
*Posted: 2025-08-22T20:41:54.547Z*

This worked beautifully, thank you!!

---

## [Reply #4] Philip Thatcher (@pthatcher)
*Posted: 2025-08-28T23:08:49.097Z*

[@BrandonBare\_Hamilton](/u/brandonbare_hamilton) Is it possible to set labwareId visibility in a similar manner?

---

## [Reply #5] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-08-29T16:53:13.985Z*

Hi [@pthatcher](/u/pthatcher) ,

You actually can use the default **HSLDeckVisualize** library to update labware visibility state. Either **UpdateUsedLabware** or **UpdateLoadedLabware** should do the job.

[![image](images/6480_001_95319df93158920fbe35769a4cc5f5c2b990c7a6.png)

image495×226 15.1 KB](images/6480_001_95319df93158920fbe35769a4cc5f5c2b990c7a6.png "image")

---
