# Get all LabwareID at one position

- **Topic URL:** https://labautomation.io/t/get-all-labwareid-at-one-position/5987
- **Topic ID:** 5987
- **Total Posts:** 4

---

## [Question #1] Andrea (@andrea)
*Posted: 2025-05-05T23:18:50.462Z*

My deck layouts are set up with several unique labware on one position which makes scanning the plate barcodes with the Autoload cumbersome because it prompts the user to select which labware to associate the barcode with. I was hoping to find a single step which pulls all labwareIDs at a given position so that I can iteratively remove the ones that are not being used using DevRemoveLabware. I checked the usual suspects (HSLDevLib, HSLLabwareStateLib, HSLLabwrAccess) but none have what I want. Thanks in advance!

---

## [Reply #2] Anatoly Myaskovsky (@thetoly)
*Posted: 2025-05-06T13:59:01.063Z*

One way I’ve gotten around having the user select which labware is associated with a given location is by only having one piece of labware configured in the layout and then in the method adding labware as needed with the HSLLabwrAccess::AddLabwareToTemplateSite function. Pair this with HSLLabwrAccess::GetDefaultSequenceForLabwareID  
and  
HSLLabwrAccess::GetTransportSequenceForLabwareID  
you may also need to sort the default sequence if needed. This was a great workaround for us for this type of behavior…

---

## [Reply #3] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2025-05-08T14:10:19.515Z*

Hi [@andrea](/u/andrea),

1. The function you’re looking for is the “GetLabwareIDsAndTemplateSiteIDsForTemplateID” function from the HSLLabwrAccess Library. This function requires input of the name of a Template (e.g. “PLT\_CAR\_L5\_DWP\_0001”) and returns two arrays: one array of the sites on the Template which have associated Labware and one array with the Labware IDs that line up with those sites.
2. An alternative method is to disable the dialog from popping up using the System Config Editor. The ‘Ask for labware dialog’ setting can be found in the Instrument Settings tab (e.g. ML\_STAR), under Barcode Settings, and toggled On/Off. Turning it Off will cause Run Control to automatically assign the barcode to the labware with the lowest Z-coordinate without showing the dialog (a warning will show in the Trace file stating this). This technique can be used in tandem with the VirtualLabware library to temporarily shift the target labware to a lower Z position (whatever is lowest relative to the other labware), scanned, then shifted back to its original coordinate.

[![image](images/5987_001_dd6d5089999aa0b99ed915bc999fe87df402280d.png)

image721×392 25.2 KB](images/5987_001_dd6d5089999aa0b99ed915bc999fe87df402280d.png "image")

![{B8E2DD6F-FE04-4492-911C-55CA037BD80C}](images/5987_002_bf585d2e20c211ee6bed9b642329354403541b0e.png)

[![{4DC9E5D2-E9A6-4620-917C-173199BF8F45}](images/5987_003_56712e5712807b8ccd461b1809389de1fe0bb472.png)

{4DC9E5D2-E9A6-4620-917C-173199BF8F45}575×129 10.7 KB](images/5987_003_56712e5712807b8ccd461b1809389de1fe0bb472.png "{4DC9E5D2-E9A6-4620-917C-173199BF8F45}")

Thank you,  
Dan

---

## [Reply #4] Andrea (@andrea)
*Posted: 2025-05-12T22:52:23.049Z*

Thank you! I must have overlooked that function in my initial search. Both of those solutions are perfect.

---
