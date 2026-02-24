# Leaking CO-RE Head 96

- **Topic URL:** https://labautomation.io/t/leaking-co-re-head-96/4730
- **Topic ID:** 4730
- **Total Posts:** 5

---

## [Question #1] Oleksandr (@Oleksandr)
*Posted: 2024-10-18T11:45:18.004Z*

Hello,

Did someone have problem like this? Please watch the video.

[IMG\_1448.MOV](https://mailenaminenet-my.sharepoint.com/:v:/g/personal/o_olishchuk_enamine_net/EVM8ko_9u1VCr3DJm9tqgVsBPewk4G02dv00E36iCuYwIw?e=G8SO9v)

We replaced some O-rings, it doesn’t help… Could you explain what this issue is? What should we do next?

Many thanks for any help!

---

## [Reply #2] tarun.chapman (@tarun.chapman)
*Posted: 2024-10-18T12:03:57.079Z*

A few (perhaps silly) questions -

1. Is that just water, being used for demonstration purposes?
2. Which tip type are those and have you tested those tips on the 8 channels as well?
3. Do you have the log from a maintenance and verification run on the head?
4. When was the last time you cleaned the head?

---

## [Reply #3] Oleksandr (@Oleksandr)
*Posted: 2024-10-18T13:20:38.925Z*

1. DMSO.
2. 1000μl Clear tips. Yes, no problem with 8 channels.
3. We do only the maintenance (daily + weekly)… [Starline.zip](https://mailenaminenet-my.sharepoint.com/:u:/g/personal/o_olishchuk_enamine_net/EasFr26frtBBv5JN8h0qOuEBWAD7emTUuFFA8PO_hBa7Eg?e=8cbWwq) never done the verification.
4. We have never done it. Do we need to call the service or could make it our own? We did a calibration with a tool for Head 96 and we had been working actually. It just happened recently.

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-10-18T13:55:41.774Z*

Hi [@Oleksandr](/u/oleksandr) ,

It looks like your retract distance isn’t enough to ensure the tips are out of the liquid before an air gap can be aspirated. See below for where your air gap aspiration is actually happening:

![image](images/4730_001_35036b301ae296a1554f19a5da1cebe9b32e21c1.jpeg)

Try using 35-40 mm retract distance so that the air gap can be aspirated after the reagent. This will give you the extra barrier to prevent dripping.

![image](images/4730_002_590b0e2df611756a0d48c0df08633b796c224e60.png)

---

## [Reply #5] tarun.chapman (@tarun.chapman)
*Posted: 2024-10-18T13:55:51.231Z*

Great, good to know. Have you tested with other liquids and observed similar things or is it just with DMSO? In the weekly maintenance report in that Zip folder is says that the 96 head hasn’t had the tightness check performed as part of the report, it might be worth doing that just to see if it recognises it as successful or faulty.

---
