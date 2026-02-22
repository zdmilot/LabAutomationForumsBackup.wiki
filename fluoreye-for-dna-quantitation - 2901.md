# Fluoreye for DNA quantitation

- **Topic URL:** https://labautomation.io/t/fluoreye-for-dna-quantitation/2901
- **Topic ID:** 2901
- **Total Posts:** 7

---

## [Question #1] Donald Fraser (@Donald-BrokenStringBio)
*Posted: 2024-02-05T17:48:18.125Z*

Hello,

Wondering if anyone has any experience, or data with using the Fluoreye for quantitating DNA yet? E.g. Qubit reagents. I’m not expecting it to be able to match a plate reader for performance, but I’m very interested to hear thoughts on it! ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #2] bowlineknot (@bowlineknot)
*Posted: 2024-02-06T05:49:45.559Z*

Isn’t this product brand new? Not sure if there is enough in field units for someone to chime in on.

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-02-07T12:59:15.302Z*

Yes, the product is new and we’re showcasing it at SLAS. Hopefully, in the near future, we will host a webinar on Fluoreye. I will have to look into what beta testing was done by my colleagues in Europe. Stateside, [@NickHealy\_Hamilton](/u/nickhealy_hamilton) got a chance to set it up and assess it on the VANTAGE platform in preparation for training the internal teams. He was quite impressed by the device and its readiness for product launch!

For now though, please check out our website which has a video and flyer:

<https://www.hamiltoncompany.com/automated-liquid-handling/small-devices/fluoreye>

---

## [Reply #4] Brandon (@Brandon)
*Posted: 2024-02-07T15:13:49.295Z*

Alright, Can you put 5 on the same deck at the same time and measure 5 different plates concurrently, as long as they are on the same carrier?

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-02-07T17:53:05.725Z*

For the initial launch, it will support 1 channel/device at a time. But we are eager for more feedback and ideas to make further improvements and multiple devices at a time has certainly come up! Please let me know the application and throughput needs so we understand your use case more!

---

## [Reply #6] Dirk van Essen (@dirkvanessen)
*Posted: 2024-02-07T18:12:35.359Z*

Yes… we use the qubit reagent that you can buy of the shelf and use it in our own qc for volume verification for the Tecan Fluent.

I have more info if you need, but send DM if needed

---

## [Reply #7] Dirk van Essen (@dirkvanessen)
*Posted: 2024-02-08T11:08:20.162Z*

We have created a script called ‘AirFCA QC test’ on our Tecan Fluent that we perform monthly to make sure the AirFCA is pipetting within our specified specification for Accuracy and CV for each AirFCA pipetting channel.  
A deviation of <5.0 % is seen as a PASS, between 5.0% and 10.0% is seen as a WARNING and >10.0% is seen as a FAIL. If we have a fail then at least we have something to show for when we contact the vendor (never happened to this point).

We use the Qubit Flex (for strips of 8) for measurement.  
Reagents = Qubit™ Flex System Verification Assay Kit - Catalog number: Q33254

Pipette 200µL blank buffer as standard 1  
Pipette 200µL of Red or Green dye as Standard 2

Pipette a ratio for volume verification (we use 6 strips so 6 repeats for each channel):  
X µL of blank buffer  
200 - X µL of Red or Green dye

Measure standards QC-strips on the Qubit Flex and select the correct assay  
2 Standards GREEN = dsDNA BR assay  
2 Standards RED = RNA BR assay  
3 Standards = Protein assay (possible, but not done frequently in our lab)

Mix all Qubit strips properly and spin down  
Make sure the orientation of all strips is the same as during pipetting  
Measure samples and export data  
Used the exported measurement data to calculate the volumes for each pipetting action

In the attached picture you can see that the template we made gives all the required information.  
Additional tabs for the raw Qubit data, volume calculations, interpolation plots and Report.

[![Volume verification report](images/2901_001_af0c0480bcd8de86f3daa2fe9c6bcc347208d034_2_289x500.png)

Volume verification report635×1097 216 KB](images/2901_001_af0c0480bcd8de86f3daa2fe9c6bcc347208d034_2_289x500.png "Volume verification report")

---
