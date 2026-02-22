# How to View Labware Definitions (Venus 4)

- **Topic URL:** https://labautomation.io/t/how-to-view-labware-definitions-venus-4/3209
- **Topic ID:** 3209
- **Total Posts:** 6

---

## [Question #1] helizabeth (@helizabeth)
*Posted: 2024-03-18T17:41:35.288Z*

Hello,

Apologies for the surface level question, I’ve been working with Venus 4 for a few months and noticed that when choosing cLLD for aspirations, there is a “from Labware Definition” option. I do not know whether I would use this option or not, but I became curious of what the labware definition had the cLLD sensitivity set at. However, when I go to the .lay and select a position I go to Properties > View Definition I do not see anything about cLLD settings.

Is there somewhere else that labware definitions are viewable with this detail?

Thank you!

---

## [Reply #2] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2024-03-18T18:31:32.567Z*

Hi [@helizabeth](/u/helizabeth),

The “From Labware Definition” option for cLLD in pipetting steps comes from the Labware’s Container Definition (.ctr file). The Deck Layout Editor only allows viewing of the Rack Definition (.rck) when right-clicking and selecting “View Definition”. The Rack Definition will show the Container Type, which references the Container File that can be opened in the Labware Editor:

![image](images/3209_001_0d6c3f51fe1919a21f04a783a8c797ffb58cd670.png)

Labware Editor can be accessed by clicking on the flask icon along the top toolbar in Method Editor:

![image](images/3209_002_7379e6ae0afa653e86f81a8310ed4185ff0275a7.png)

The Container Definition will have the “Capacitive LLD” parameter available towards the end of the first window:

[![image](images/3209_003_e4e37357c604721b023f42f15f5f93bd5d15a2c4.png)

image506×547 10.8 KB](images/3209_003_e4e37357c604721b023f42f15f5f93bd5d15a2c4.png "image")

For some more information regarding this parameter in VENUS 4/Legacy Labware Editor, refer to this post <https://forums.pylabrobot.org/t/clld-parameter-in-labware-definition/2542>, and the following:

> In the Legacy version of Labware Editor, there is a parameter available for the Container files which allows setting a default “Capacitive LLD” sensitivity:
>
> ![image](images/3209_004_2c69de512bbd0e0687d829fde436221cbc4fa68f.png)
>
> It is possible to create and save a Container definition with either a 0 or 5 setting from the drop-down, however firmware only supports values 1 through 4 (Very High, High, Medium, Low; respectively). If a Container with a 0 or 5 setting is used in a method where an Aspirate/Dispense command uses the “(5) From Labware Definition” setting for “Capacitive LLD sensitivity”, an error is not generated at runtime. Instead, a 0 or 5 will automatically be converted to a 4 (“Low”) sensitivity in the given pipetting step.
>
> ![image](images/3209_005_a0e89ef3278e94ca921502c676a452779defdd6d.png)
>
> This is important to keep in mind when troubleshooting Liquid Level Errors.

Thank you,  
Dan

---

## [Reply #3] helizabeth (@helizabeth)
*Posted: 2024-03-19T12:53:37.750Z*

Hello Dan,

Thank you so much for the detailed reply!

---

## [Reply #4] S (@Ham)
*Posted: 2025-04-01T19:30:26.766Z*

Hello,

I know that this is an old thread, but I have a quick question that is directly related to the answer provided.

How do you view the container definition within the Labware Editor? As shown below, I can only find the Rectangular Rack Definition or the other 2 options shown in that top list (ex. Microliter plate). I’m not seeing an option to view the Container.  

[![cLLDDefinitionQuestion](images/3209_001_26cd6a5de73f39d891c0ee69b00d80e09f45704c_2_690x362.png)

cLLDDefinitionQuestion1426×750 39.1 KB](images/3209_001_26cd6a5de73f39d891c0ee69b00d80e09f45704c_2_690x362.png "cLLDDefinitionQuestion")

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2025-04-01T19:51:37.413Z*

The container definition, \*.ctr is separate from the rack definition, \*.rck. You can open the container file and view and edit it in the Labware Editor. The rack definition must be linked to a container definition and you can have multiple rack definitions associated with the same container.

---

## [Reply #6] S (@Ham)
*Posted: 2025-04-07T14:50:54.471Z*

Thank you!!

---
