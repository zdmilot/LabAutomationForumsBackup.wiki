# Clearance Height Issues

- **Topic URL:** https://labautomation.io/t/clearance-height-issues/6366
- **Topic ID:** 6366
- **Total Posts:** 29

---

## [Question #1] InnerKK (@InnerKK)
*Posted: 2025-07-31T23:16:46.904Z*

Hi All! I’m a little confused about the clearance height error that our robot is throwing with the alpaqua magnet. It’s currently sitting on a APE\_Carrier, which we were told to use the PLT\_CAR\_L5AC definition for. The problem arises when I try to put a 2mL deepwell plate on top of the magnetic rack - the STAR keeps throwing an error that the labware clearance height is larger than the instrument traverse height. However, when I measure everything it seems like it should fit fine. I also added up the template and plate heights in the labware definition and it only comes out to 207.2. I feel like I’m missing something obvious, but I’m not sure what it is. Any help would be greatly appreciated!

[![Screenshot 2025-07-31 at 3.05.38 PM](images/6366_001_87b480a68297ea5c7eee30d99186e439b06a5599.png)

Screenshot 2025-07-31 at 3.05.38 PM493×256 45.7 KB](images/6366_001_87b480a68297ea5c7eee30d99186e439b06a5599.png "Screenshot 2025-07-31 at 3.05.38 PM")

[![20250731_152037](images/6366_002_7ff2f6aa7aad4c9bd90ceea2968b96b889870eaf_2_375x500.jpeg)

20250731\_1520371920×2560 299 KB](images/6366_002_7ff2f6aa7aad4c9bd90ceea2968b96b889870eaf_2_375x500.jpeg "20250731_152037")

---

## [Reply #2] Matthew Smith (@MatthewSmith_Hamilton)
*Posted: 2025-08-01T16:42:21.602Z*

HI [@InnerKK](/u/innerkk) ,

Would you be able to provide your rack and container definitions? There is more than just the rack and container geometry heights that add into the height that Venus checks for clearance. For example, check to see if the two file’s have clearance heights that are significantly higher than the heights of their geometries (rack or container total z-height might be something like 30 and the clearance height could be 45). Also check to make sure the container base offset to the rack is correct along with the container base thickness. If these are higher in the definition than what you measure then your labware definition is falsely forcing the containers to be higher than they should be, further increasing the clearance height that Venus calculates.

Matt

---

## [Reply #3] InnerKK (@InnerKK)
*Posted: 2025-08-01T16:52:33.307Z*

Hi Matt,

Thanks for responding! Here are the 3 definitions I’m working with:

96-well DWP

[![Screenshot 2025-08-01 at 9.49.07 AM](images/6366_001_fb80f9cf4a4372f202bdd9c067621b2086d98bbb.png)

Screenshot 2025-08-01 at 9.49.07 AM550×387 27.2 KB](images/6366_001_fb80f9cf4a4372f202bdd9c067621b2086d98bbb.png "Screenshot 2025-08-01 at 9.49.07 AM")

Alpaqua Magnet

[![Screenshot 2025-08-01 at 9.49.49 AM](images/6366_002_d4be90b33de4dfc1db51d206c174ddde1eef4088.png)

Screenshot 2025-08-01 at 9.49.49 AM614×427 43.9 KB](images/6366_002_d4be90b33de4dfc1db51d206c174ddde1eef4088.png "Screenshot 2025-08-01 at 9.49.49 AM")

Carrier

[![Screenshot 2025-08-01 at 9.50.17 AM](images/6366_003_f6adf31268677e266ab98eb804a3e8b4ffee90fb.png)

Screenshot 2025-08-01 at 9.50.17 AM551×455 48.2 KB](images/6366_003_f6adf31268677e266ab98eb804a3e8b4ffee90fb.png "Screenshot 2025-08-01 at 9.50.17 AM")

I’ll also check the container base offset and thickness.

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-08-01T16:57:39.335Z*

Hi [@InnerKK](/u/innerkk) ,

The message that you are seeing in deck layout is calculated from the labware’s current position in space and uses the clearance height from the labware measuring from the bottom of the skirt. If that value exceeds 245.0 then the warning that you see will be thrown.

Based on your measurement, I see that the top of the plate sits at 15 cm (150 mm). The zero point of the deck layout is 100 mm below the deck, so adding that to your measurement would put it at 250 mm at the top of the plate which is 5 mm over the safe travel height. You can verify this by closing the door and slowly pulling the carrier out. The bottom of the door is 245.0 (145.0 mm from the deck). If the plate makes contact with the door, then the channels will also make contact with the plate.

The 266.96 number depends on the labware definition (clearance height) and the teaching of the plate but based solely on your measurement picture I believe that your labware will sit too high.

To accommodate an Alpaqua magnet and a 2 mL DWP, you will need a lower MFX module like the one shown below:

[![image](images/6366_001_23eb1e061776bcba0d7372320b0f462ab2f39a6b.png)

image283×245 10.4 KB](images/6366_001_23eb1e061776bcba0d7372320b0f462ab2f39a6b.png "image")

This will lower the plate height down to accommodate for the added height of the magnet. It should look like this:

[![image](images/6366_002_742d5a713c0d6ad27c8797116704b43a41cc8497.png)

image738×342 42.5 KB](images/6366_002_742d5a713c0d6ad27c8797116704b43a41cc8497.png "image")

We also offer an even lower module where there is no riser at all which sets the magnet effectively on the carrier base.

---

## [Reply #5] InnerKK (@InnerKK)
*Posted: 2025-08-01T17:06:03.055Z*

Hi Brandon,

Ahhh ok that makes. I did the door test and my current setup definitely won’t work haha. I will look into the MFX module, I think that would be the best solution for us. Thanks so much for responding, I really appreciate it!

---

## [Reply #6] bowlineknot (@bowlineknot)
*Posted: 2025-08-01T21:48:40.114Z*

FYI, I’m not too big of a fan having a magnet on a autoloadable carrier, its doable. The reason being is that we have had a few instances where an operator knocked the magnet off of the carrier and break one of the tabs on the magnet. We usually keep a few spares in this case, and either buy another spare or send it out for repair.

Also, I like to label the orientation of the magnet, some operators like to rotate them all the time.

---

## [Reply #7] UCantBcereus (@UCantBcereus)
*Posted: 2025-08-04T12:16:38.424Z*

Hi Brandon,

Is the bottom of the door 145 mm from the deck for all enclosed Hamilton liquid handlers (Star/Star-V/Starlet/Vantage)?

---

## [Reply #8] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-08-04T13:26:58.490Z*

Hi [@UCantBcereus](/u/ucantbcereus) ,

Yes it is. The door can be used as a clearance test for all STAR and Vantage devices.

---

## [Reply #9] InnerKK (@InnerKK)
*Posted: 2025-08-04T22:33:40.269Z*

Hi Brandon,

A different question that applies to this same problem - we got a shorter carrier and I’m trying to train it with the probe, but I keep getting the error “Move probe is not allowed in simulate mode” (Qx28-Qx1-Qx3). I tried it with one of the original carriers and still got the same error. The robot is not in simulation mode, am I just missing something here? I haven’t tried to teach a new carrier before, only labware, so I’m wondering if I’m doing it wrong. Thanks!

---

## [Reply #10] InnerKK (@InnerKK)
*Posted: 2025-08-05T00:52:06.687Z*

Never mind, I figured it out! I didn’t realize that there was a simulator on/off button on the GUI that overrides the simulation on/off on the run control.

---

## [Reply #11] Anatoly Myaskovsky (@thetoly)
*Posted: 2025-08-05T16:06:20.156Z*

if that position is strictly for the magnet, have you thought about removing the brackets on the side and fixing the top of the nest directly to the bottom of the carrier via the supports? I can send pictures if that helps, this was the only way we were able to use a magnet with deep well plates and 1000uL tips.

---

## [Reply #12] InnerKK (@InnerKK)
*Posted: 2025-08-05T20:40:10.213Z*

Hi thetoly,

That’s actually what we ended up doing! We basically just removed the “legs”, and then 3D printed some small supports that lined up with the top part screw holes and the bottom part screw holes since the holes don’t match up and it works great!

---

## [Reply #13] InnerKK (@InnerKK)
*Posted: 2025-08-05T23:10:21.635Z*

[@thetoly](/u/thetoly) when you first added yours to the STAR, did you just manually change the Z-height values or did you teach the robot where the Z-height of the new carrier using the probe? And if you did use the probe, did you just use it on the carrier or did you add a plate first? Thanks!

---

## [Reply #14] Anatoly Myaskovsky (@thetoly)
*Posted: 2025-08-11T16:00:11.311Z*

Sorry just getting back to this, didn’t see the update. We re-taught the location of the plate on the magnet based on the new labware height using the probe/head. We did adjust the height of the carrier (new carrier definition) as well to reflect the graphic representation (so the plate doesn’t sit under the carrier in the layout) and Z limit considerations.

---

## [Reply #15] InnerKK (@InnerKK)
*Posted: 2025-08-15T22:10:56.970Z*

[@thetoly](/u/thetoly) did you transport the DWP on and off the magnet using the iSwap or CO-RE grippers? I’ve adjusted the heights of the carrier and the magnet but its still saying the labware is too high to move when I try and use the iSwap.

---

## [Reply #16] InnerKK (@InnerKK)
*Posted: 2025-08-15T22:21:54.669Z*

Never mind, I figured it out. The default grip height for the plates I’m using was 3mm, not 13mm, so that’s why it was throwing an error.

---

## [Reply #17] fufu2343 (@fufu2343)
*Posted: 2025-09-18T18:46:02.784Z*

Hi, just curious. Did you find this specific MFX module? Did you find it helpful?

---

## [Reply #18] InnerKK (@InnerKK)
*Posted: 2025-09-18T18:59:30.074Z*

Hi! We actually just ended up taking the side supports off the APE carrier, and then our engineering team 3D printed some screw adapters for us (the screw holes at the top of the legs and the bottom don’t match up). For the carrier definition I just subtracted the height by the difference between the legs and the support and it works great!

---

## [Reply #19] fufu2343 (@fufu2343)
*Posted: 2025-09-18T20:16:05.082Z*

wow that’s impressive!

---

## [Reply #20] InnerKK (@InnerKK)
*Posted: 2025-09-18T20:25:59.933Z*

It was really easy! I think someone posted in the 3D print topics a similar support piece? If I find it I’ll link it here!

---

## [Reply #21] Jordan (@desert_platypus)
*Posted: 2026-01-07T23:27:44.839Z*

Hi [@BrandonBare\_Hamilton](/u/brandonbare_hamilton) - I’m wondering if you can send a .x file and template definition for this MFX module (6605486-01). I just purchased a handful of these and am not seeing it in the labware assistant by default. I was able to find the definition & 3D model for the Alpaqua Magnum FLX itself in this site’s labware archive, but not for this particular module. Thank you in advance!!

---

## [Reply #22] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2026-01-08T20:16:58.303Z*

Hi [@desert\_platypus](/u/desert_platypus) ,

MFX modules need to be built based on the configuration that they are set up on the carrier. VENUS 6 has an option to build these carriers from a selection list at each site. Unfortunately, we don’t have a specific module for part number 6605486-01, but we do have one that is very close to this module.

[![image](images/6366_001_2a15b0c9f6d24feab1072f956408e655b56f69e3.png)

image875×436 27.4 KB](images/6366_001_2a15b0c9f6d24feab1072f956408e655b56f69e3.png "image")

You can add the Alpaqua carrier definition on top of the module on the deck layout (template on a template) which then allows you to stack a plate on that for the stacked module.

[![image](images/6366_002_df03b4e24897eb1caa91da8c2852373ad0a30332.png)

image570×579 22.8 KB](images/6366_002_df03b4e24897eb1caa91da8c2852373ad0a30332.png "image")

If you have VENUS 6 installed, I recommend building the carrier from the labware editor tool. If not, I can build the carrier for you, but I need to know the configuration of your carrier first.

---

## [Reply #23] Jordan (@desert_platypus)
*Posted: 2026-01-08T20:40:01.208Z*

Thanks much for getting back to me! I should clarify that I’m running Venus 4 still (validated/clinical) so using the labware assistant to build the base carrier + labware editor for the racks (and in this case additional template).

I don’t have an issue actually creating the template/carrier myself - the 3d model would be a nice to have though. But if you want to send over the 188293 template and corresponding .x file I can use as a starting point that would be appreciated! I can just adjust the height if needed and drop it in.

---

## [Reply #24] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2026-01-08T20:52:56.524Z*

Hi [@desert\_platypus](/u/desert_platypus) ,

If you can share a picture of your carrier, I can build it for you. Keep in mind for VENUS 4, template on template isn’t directly supported. That was added in VENUS 5, but you can get around it by adding the Alpaqua Template to the yellow space off of a carrier in space (let go of the left click) and then drag it from there to the template site that it is resting on.

**Note:** Sample tracking will be broken from that particular site. This is not an issue from VENUS 5 and up. I know that won’t help you in this scenario but just letting you know this feature was added.

---

## [Reply #25] Jordan (@desert_platypus)
*Posted: 2026-01-08T21:20:29.038Z*

Got it - thanks. Here is my setup right now. I’ve got a precision tab base on position 3, this is where I’d like to set 6605486-01 (with the magnet on top of course). The HHS and DWP module can remain in the same positions. So:

Base - 55574-01 (7 slot fixed carrier)  
Position 1 - HHS 2mm NuncDWP  
Position 2 - Empty  
Position 3 - 6605486-01 (Alpaqua module + magnet)  
Position 4 - MFX DWP module

[![image](images/6366_001_5ae421d947c37cb2e79f851408128ac9e9fc67ce.png)

image560×236 4.97 KB](images/6366_001_5ae421d947c37cb2e79f851408128ac9e9fc67ce.png "image")

From deck layout (has racks on pos 3/4):

[![image](images/6366_002_c52abb90bca8a4092280797e013284334e1ffaed.png)

image142×486 14.8 KB](images/6366_002_c52abb90bca8a4092280797e013284334e1ffaed.png "image")

---

## [Reply #26] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2026-01-09T15:30:15.396Z*

Hi [@desert\_platypus](/u/desert_platypus) ,

Here is the carrier with the magnet added:

[![image](images/6366_001_a20e29571104f558c1cdf4ad83a4b80fff954c46.png)

image752×640 52.8 KB](images/6366_001_a20e29571104f558c1cdf4ad83a4b80fff954c46.png "image")

Here is the carrier with the magnet removed:

[![image](images/6366_002_b9d721fa5f179bf501de051e2e22c20d32730ca9.png)

image920×649 63.8 KB](images/6366_002_b9d721fa5f179bf501de051e2e22c20d32730ca9.png "image")

Both the tml and the .x file can be downloaded from the link below:

[MFX\_CAR\_HHS\_MagPosition\_DWP.zip](https://hamiltonmarketing-my.sharepoint.com/:u:/g/personal/brandon_bare_hamiltoncompany_com/IQAMwpCmH9xFQ7mI36cuc4YiAbwIKdLqVV575zJm-VwBk_A?e=jwnUf5)  
**Password:** Hamilton2026

---

## [Reply #27] Jordan (@desert_platypus)
*Posted: 2026-01-09T16:47:38.724Z*

Thank you!

---

## [Reply #28] infy (@infy)
*Posted: 2026-02-01T23:30:07.586Z*

Thanks for posting this. I am new to Hamilton Venus and was wondering where to get the Alpaqua Magnum FLX template from?

---

## [Reply #29] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2026-02-02T21:01:01.676Z*

Hi [@infy](/u/infy) ,

This labware definition is uploaded to a repository that can be accessed from the post below under the **this link** web link. :

![](images/6366_001_1720_2.png)
[Library Downloads (Links)](https://labautomation.io/t/library-downloads-links/1052) [Hamilton (Venus)](/c/hamilton-venus/7)

> See [this link](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2) for a shared folder I put together. Anything with Hamilton as a prefix are folders containing content from Hamilton.
> I also created a [User Created Content folder](https://download.hamiltonsupport.com/wl/?id=SHSacPZ57a4frXKDKAY8F3UxVB7E8h3j) where anyone can upload files. It may make more sense for that user content section to be hosted on this site and moderated/controlled accordingly.
> For now, I populated the Hamilton area with commonly used material, but if you have any requests, let me know and I will just post what I have to the pertinent section.
> I fi…

It says Library Downloads, but it has labware uploaded as well.

---
