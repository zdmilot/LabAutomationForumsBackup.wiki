# Hamilton Nimbus384 tip eject z-offset problems

- **Topic URL:** https://labautomation.io/t/hamilton-nimbus384-tip-eject-z-offset-problems/3622
- **Topic ID:** 3622
- **Total Posts:** 4

---

## [Question #1] Erik Werner (@Erik)
*Posted: 2024-05-13T15:54:31.956Z*

Hey guys,

First post here - I see lots of great resources and I’m happy to be a part of the community. Hoping someone can help with some issues I’m having with a Hamilton Nimbus 384.

I have noticed that when ejecting tips back into a tip rack, the head pushes down on the tip rack. This causes the bracket that mounts the head to the gantry to flex. We move tips around in racks frequently and I’m concerned that this repeated flexing will cause the head to loosen and fall out of alignment. The head was starting to pitch forward just before our first PM and it was realigned and calibrated then, but I don’t know how long that will last.

Some details on the problem:

- The Z-position of the head during tip pickup looks correct. This only happens on tip eject.
- This only happens when ejecting tips from a Method. When I pickup and eject tips from User Control / Teaching the Z position looks perfect on both pickup and ejection.
- When ejecting tips in a Method, the Z position of the head is about 2.5 mm lower than when ejecting tips in User Control / Teaching (pictures attached).
- I can adjust the teach point of the tip rack so it will eject tips nicely, but then on tip pickup the head doesn’t go down far enough to pick up the tips correctly (the tips are not fully seated on the probes).
- This behavior is consistent at all positions of the deck.
- I am using the default deck layout and labware definitions that were provided when the instrument was first installed/verified by Hamilton.
- The instrument was purchased new about a year ago and it just had the head calibrated during a PM.

I’m still learning exactly what I can expect from this instrument. Is this behavior expected? Is there anything I can do to change it? It looks like there is some additional offset of about 2.5 mm being applied to the Z-position of the head when the instrument ejects tips from a method.

Thanks in advance for any help or ideas.

[![Tip eject final z - user control teaching - good](images/3622_001_a7c1d1fe4d2f996c3ace573c0a9c80038a150930_2_690x406.jpeg)

Tip eject final z - user control teaching - good3680×2170 915 KB](images/3622_001_a7c1d1fe4d2f996c3ace573c0a9c80038a150930_2_690x406.jpeg "Tip eject final z - user control teaching - good")

  

[![Tip eject final z - method - bad](images/3622_002_183b968dd53d775111d3dcbd84e66dd542c803bc_2_690x406.jpeg)

Tip eject final z - method - bad3680×2170 925 KB](images/3622_002_183b968dd53d775111d3dcbd84e66dd542c803bc_2_690x406.jpeg "Tip eject final z - method - bad")

  

[![MPH head flex - before tip crush](images/3622_003_b5c39f7e64c2e5082b7d622f63be17e9d0edf2f6_2_690x406.jpeg)

MPH head flex - before tip crush3680×2170 900 KB](images/3622_003_b5c39f7e64c2e5082b7d622f63be17e9d0edf2f6_2_690x406.jpeg "MPH head flex - before tip crush")

  

[![MPH head flex - after tip crush](images/3622_004_c2234f80bc9484901a75f907b0ebfb09f4071c89_2_690x406.jpeg)

MPH head flex - after tip crush3680×2170 822 KB](images/3622_004_c2234f80bc9484901a75f907b0ebfb09f4071c89_2_690x406.jpeg "MPH head flex - after tip crush")

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-05-13T16:50:27.004Z*

Hi Erik,

Welcome to the forum! Can you please confirm you’re using the conductive 384 tip labware definition (may also be labeled NTR)?

Aside from that, it may be best to involve your local support team. Please let me know if you’re interested in pursuing this option and I can help get you in touch with them!

Thank you,

-Eric

---

## [Reply #3] Erik Werner (@Erik)
*Posted: 2024-05-14T02:27:16.564Z*

Hi other Eric

Thanks for the reply! So I take it this is not expected behavior?

The labware definition is `384head_384tips_50ul.rck` - so it doesn’t specify clear or conductive tips. I’ve tested it with both types of types and the behavior is the same regardless.

I’ll reach out to our FSE and see if they can help with this. Thanks!

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-05-14T14:59:22.327Z*

Hi Erik,

I don’t have ready access to a NIMBUS 384 VM but for the STAR/VANTAGE product line, the 384head\_384tips\_50ul.rck definition is for Axygen tips. For the Hamilton 384 50μL tips in NTRs the definition is: TIP384\_384TIPS\_NTR\_50ul.

I would defer to the local team to investigate further - I have let them know of your issues and they should be following up.

Thank you,

-Eric

---
