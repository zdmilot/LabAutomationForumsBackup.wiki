# iSWAP movement constraints on a STAR with 16 pipettes

- **Topic URL:** https://labautomation.io/t/iswap-movement-constraints-on-a-star-with-16-pipettes/3488
- **Topic ID:** 3488
- **Total Posts:** 5

---

## [Question #1] Ben (@ben)
*Posted: 2024-04-20T01:42:06.304Z*

We have a STAR with 7 integrated devices: 4 on the sides & 3 in the front. To increase throughput, we are considering upgrading from 8 to 16 pipettes. Does anyone have a clear understanding of how much the iSWAP movement is constrained with a 16-pipette system?

We are especially concerned about access to integrated devices on the front left and right sides of the STAR, outside of the robot.

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-04-22T13:53:10.217Z*

Hi Ben,

Adding 8 more channels would create some access restrictions to the front-most positions. See below for a mockup using our internal quoting configuration software:

[![image](images/3488_001_2c1e76d44e9e5c9be4c02cbbe9b8bb3381e22995_2_690x379.png)

image1117×614 52.8 KB](images/3488_001_2c1e76d44e9e5c9be4c02cbbe9b8bb3381e22995_2_690x379.png "image")

I would recommend contacting your local sales support team as they can coordinate with our internal Custom Solutions team to model the setup to give you an accurate answer and account for other factors. Let me know if you need any assistance in getting in touch with them.

-Eric

---

## [Reply #3] bowlineknot (@bowlineknot)
*Posted: 2024-04-22T18:31:02.870Z*

This graphic helped me out.  

[![image](images/3488_001_f153fd311e6f9fbb7281db08f6656cd1260d1bd1_2_690x399.png)

image1261×730 143 KB](images/3488_001_f153fd311e6f9fbb7281db08f6656cd1260d1bd1_2_690x399.png "image")

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-04-22T18:41:09.674Z*

That is actually what these lines signify as well.

![image](images/3488_001_23d694bceab9e2a0a6d698daaeee3f84db4114a2.png)  
![image](images/3488_002_de217a90a5cfc669638e1bd621a3f1914c2d22cc.png)

For the number of channels shown, those lines signify where random access exists.

---

## [Reply #5] Ben (@ben)
*Posted: 2024-04-22T23:13:18.286Z*

Does anyone have an answer for access to the front of the robot with p16? ie: stretching the iSWAP so integrated equipment can be placed where the autoload would typically be, in the front of the robot

---
