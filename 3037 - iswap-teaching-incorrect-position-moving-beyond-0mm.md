# iSwap Teaching Incorrect position moving beyond 0mm

- **Topic URL:** https://labautomation.io/t/iswap-teaching-incorrect-position-moving-beyond-0mm/3037
- **Topic ID:** 3037
- **Total Posts:** 5

---

## [Question #1] Brandon (@Brandon)
*Posted: 2024-02-22T18:47:02.634Z*

Hello,

I just noticed an issue with trying to teach an iSwap position into the negative x axis of a system with an extended deck.

First, is there a specific .dck file with snappable bases beyond the 0 origin more than the 3 tracks that are defined in the default .dck files?

Second, how come when teaching with the iSwap, when I Cross from 1.5 mm over the negative in 10 mm increments, it actually marks in the software 9.6 mm as moved or less, and when moving from say -11.5 “up” 10mm in the x direction the software displays -1.7mm.

Is there some firmware update to the iSwap or some way to address this. Because not only that but when picking up from the defined position less than zero, it will actually pick up correctly and moving into the positive will be fine. Then canceling the action the iSwap will actually place the plate it had just picked up incorrectly and offset enough that the placement fails.

All of this was done using adjust location and a mix of complex movements and non-complex movements with sequences defined as A1 on all identical labware.

Our sales manager had mentioned that were are some additional tests done when an ez code is place to the left of track one for iSwap, but i was not able to get additonal information at this time as to what those tests. I’m 99% confident it is not a teaching issue as this point as i thought the position correctly and it placed it back incorrectly after a pickup and crossing over the 0 point

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-02-22T21:00:28.626Z*

Hi Brandon,

There is not a default .dck or .tml option that represents the additional track sites provided by the STAR LHS deck extension. That said, this gap has been reported to SW product management to request that this be remedied. I can report back at a later date if/when this is addressed.

Regarding the executed X drive movement not matching the selected step size of 10.0mm during teaching, this may be due to movement constraints while incrementing the drive in smaller step counts at teaching speed. The reported position in the teaching interface should be true to the drives’ respective actual encoder positions. This should not induce any error between the coordinates of the location during teaching vs run time.

Regarding your particular iSWAP movement issue, it may be difficult to troubleshoot or provide guidance remotely. I would need to know the specifics of the grip directions applied during successful and problematic get and place plate steps, and any intermediate rotations executed in between.

Grip directions:

![image](images/3037_001_acb8c21c26320e7ae51dd489e2394a9f270bb1ac.png)

Ideally these details would be supplemented by a test method, run and communication traces, as well as images or videos for remote support. It is likely more effective and efficient to work with your local applications or service support team onsite to further troubleshoot. We can put you in touch if you would like to proceed via this route!

Thanks.

-Nick

---

## [Reply #3] Brandon (@Brandon)
*Posted: 2024-02-23T16:50:29.355Z*

Hi Nick,

Thanks for the answer! I have a follow up question related to some of the other iSwap questions on the forums as well.

What are considered calibrated coordinates on the system deck?  
Would defining the transport sequence as H12 rather than A1 to result in the reference the iSwap uses to place the plate in a postiive X-Pos potentially change anything?

What is the correct use of To Carrier and Complex movements for transporting labware off and on deck?

When using a To Carrier Movement does the system try to snap the labware to the carrier?

I had some success, but it was not Consistent with:

1. Get plate from on deck carrier (To Carrier Movement)
2. Place plate on off deck carrier (complex movement)
3. Get plate from off deck (complex movement)
4. Place plate on deck carrier (Complex movement) [Using to carrier movements results in the plate being placed enough distance off in the X that it crashes]

Note: The retract distance was set to zero for all complex movements, but the plate on approach moved in z down to the liftoff height that i set, then move into X a few mm to above the properly defined position then placed it down. (not sure if that is intended with complex movements, but it made me question if I had set the retract distance, but it was set to zero)

---

## [Reply #4] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-02-27T00:42:24.349Z*

Hi Brandon,

See below for responses to your followup questions:

> What are considered calibrated coordinates on the system deck?

I would need to know the variety of your specific STAR-line instrument and it’s configuration to be able to follow up with specifics, but the short and practical answer is that as long as your iSWAP/instrument has been maintained on annual intervals - and any significant collisions have been followed up by a service visit - that anywhere the iSWAP can reach via VENUS commands is within calibrated workspace. Calibration offsets do not change when deck coordinates change from positive to negative relative to deck origin. As far as the iSWAP is concerned, this change is completely arbitrary.

> Would defining the transport sequence as H12 rather than A1 to result in the reference the iSwap uses to place the plate in a positive X-Pos potentially change anything?

No, as long as you ensure that after teaching with last (H12) does not result in a non-zero labware angle this this will not have any impact at run time. This will have no bearing on how the iSWAP will approach a target location as it will use the center of the labware as it’s target X and Y.

> What is the correct use of To Carrier and Complex movements for transporting labware off and on deck?

For deck to deck iSWAP transports (within access range of the channels) then default (“to-carrier”) iSWAP transport mode is fine in almost all circumstances. This will allow VENUS to automatically decide how the iSWAP articulates to a get plate or place plate position without the programmer having to specify. This will not have any bearing on accuracy vs complex movement. Issues with transport would be more likely due to any inaccuracies with labware definitions and taught deck coordinates

Complex movement is generally only needed to be specified in two instances:

**iSWAP full extension to LHS or RHS:**

When needing to use an iSWAP grip direction that forces a full extension to left or right (off deck integration or locator positions), you can use a complex movement to force full extension by using a retract distance greater than 139.0mm. This is almost never needed for on-deck to on-deck movements.

![image](images/3037_001_2c7e9973e173a4da7c1924a33e883bffb9976eff.png)

**Hotel-style movements:**

The general intention of complex iSWAP movements are for plate placements to/from a “plate hotel” or random access plate carrier

![image](images/3037_002_0aa4a19f7d423c0aab42f3ebb499c3cbca65b414.png)

A hotel movement will use both a retract distance and a liftup height. When both of these parameters are used, the iSWAP with articulate to the required approach rotation/grip direction using a ‘buffer distance’ defined by the retract distance (will rotate prior to this X/Y coordinate so it doesn’t collide with the integration). It will then lower from traverse height to the ‘liftup height’ and then move in X/Y per the distance specified by the retract distance (because 139.0mm is greater than the iSWAP can reach with a wrist bend, this will force a full extension - if specified). At this point the iSWAP will lower in Z by the specified liftup height and release the plate, exiting in reverse order.

This effectually prevents from the hand of the iSWAP from moving to labware Z to/from traverse height prior to moving out of the way of an obstacle (plate hotel) in X/Y before moving in Z.

Neither of the above movement modes will impact iSWAP movement accuraccy,

> When using a To Carrier Movement does the system try to snap the labware to the carrier?

Snapping a labware to a carrier/template site on a deck layout serves two functions, and neither are intrinsically related to how the iSWAP interacts with a labware/location at runtime - nor does it have any influence on to-carrier vs complex movement. When you snap a labware to a carrier site, this establishes a relationship in sample tracking between the parent (carrier and its sites) and the child (plate). Additionally, this will provide a convenient default starting point for the deck coordinates of the plate, relative to the carrier site.

Once a labware is snapped to a carrier location, you can then adjust the deck coordinates from default while maintaining the ‘snap’ (sample tracking relationship). For iSWAP steps, the deck coordinates of the labware are all that matter in terms of the final target location of the iSWAP. Default vs complex movement simply alters it’s approach to said target location.

> Place plate on deck carrier (Complex movement) [Using to carrier movements results in the plate being placed enough distance off in the X that it crashes]

I need more details to provide further consult. A video is ideal, supplemented with a test method if it can be provided. This is required (or atleast run and communication traces) for further remote support. If it would be easier to be put in contact with your local support team, then just let me know!

It is important the the source labware used to teach off-deck labware is taught properly before using the iSWAP to teach and off deck position. If the labware definition and deck coordinates of the source/deck labware are incorrect, then you are trying to hit a moving target.

Thanks.

-Nick

---

## [Reply #5] Brandon (@Brandon)
*Posted: 2024-02-27T17:45:33.409Z*

Hi Nick,

I would like to say thank you for the very detailed follow-up on the matter. When I have dedicated time to allow for additional testing I’ll look into seeing what files I communicate if need me.

Unfortunately, I’ve reached out to our local apps and service team asking for some some of the additional tests are are performed by the FSE when doing calibrations, but I suspect because we canceled our service contracts and brought all maintenance in-house it is minimal priority for them at this point.

---
