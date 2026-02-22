# Read properties from .ctr file

- **Topic URL:** https://labautomation.io/t/read-properties-from-ctr-file/5193
- **Topic ID:** 5193
- **Total Posts:** 3

---

## [Question #1] Manuel (@Manuel)
*Posted: 2024-12-04T10:19:54.727Z*

Hi all,

im wondering if there is a way to read from the container properties loaded on a rack.

Im loading and adding containers onto a 32pos carrier during runtime via the DevAddContainerToRack.  
On a later workflow step i would like to read manually set properties from the containers properties.  

[![grafik](images/5193_001_2ea82c5e43bad8e473a396013deee1129414b64e_2_690x375.png)

grafik1429×778 41.4 KB](images/5193_001_2ea82c5e43bad8e473a396013deee1129414b64e_2_690x375.png "grafik")

Only way i found was to read the properties of the corresponding .rck file (in my case the carrier) but the from the .ctr loaded on the .rck.  

[![grafik](images/5193_002_a8a5ff4c8e89b4a833f032b11d9e984ae14851ed_2_690x299.png)

grafik1399×607 28.7 KB](images/5193_002_a8a5ff4c8e89b4a833f032b11d9e984ae14851ed_2_690x299.png "grafik")

Any suggestions?

Thanks!

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-12-04T17:31:36.323Z*

Hi [@Manuel](/u/manuel) ,

Using [LabwarePropertyQuery](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Libraries%2FLabware_Property_Query%20240823.pkg&mode=grid&download=1), you can parse the property from the container file using the following steps:

[![image](images/5193_001_963b68ffb0aad0e568c65bc708c01cfdf72102e7_2_405x500.png)

image693×854 55.9 KB](images/5193_001_963b68ffb0aad0e568c65bc708c01cfdf72102e7_2_405x500.png "image")

---

## [Reply #3] Manuel (@Manuel)
*Posted: 2024-12-09T13:29:04.566Z*

[@BrandonBare\_Hamilton](/u/brandonbare_hamilton) Thank you. Thats what i was searching for. Works!

---
