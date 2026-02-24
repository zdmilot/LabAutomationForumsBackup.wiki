# Error when trying to use instrument control in Venus 6

- **Topic URL:** https://labautomation.io/t/error-when-trying-to-use-instrument-control-in-venus-6/2720
- **Topic ID:** 2720
- **Total Posts:** 5

---

## [Question #1] Javier Aguay (@JavierA)
*Posted: 2024-01-09T11:23:45.746Z*

Hi all,  
I am very happy to register in the forum, I hope to be able to contribute from now on.  
Our company just acquired a Hamilton robot Microlab STAR and we are starting to get used to it. The following error appear and I have not been able to solve it, sorry if it is basic.  
Trying to get into Instrument Control panel, the following error appears:  
*An error occurred while running Vector. The error description is: The instrument configuration described in the instrument configuration file does not match the configuration reported by the instrument. (Default waste for CO-RE 96 Head is missing) (0x28 - 0x1 - 0x806)*  
It should be noted that a plate reader has been implemented in our current setup. I have tried to review the configuration files but everything is the same as when the Hamilton engineers installed it for us.  
Thank you in advance

---

## [Reply #2] Kees (@Kees)
*Posted: 2024-01-09T13:03:46.871Z*

Hi Javier, I think you’re trying to access the control panel without a decklayout file opened. At least within Venus 4, best to first open a method in the run control before accessing the control panel.

---

## [Reply #3] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-09T13:53:25.249Z*

You’ll need to add a waste option for the CO-RE 96 head to your system deck layout. There are a couple options, but the most common one is the Slide Waste:

[![image](images/2720_001_23f61831a5de408e24510f8ade94366849d21b4b_2_690x364.png)

image1389×733 44.3 KB](images/2720_001_23f61831a5de408e24510f8ade94366849d21b4b_2_690x364.png "image")

Having the waste defined on the deck layout is needed for the system to be able to go through its initialization process during runtime. Kees is right that you may also have an issue using the control panel if you don’t have a deck layout open that has the waste defined.

---

## [Reply #4] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-01-09T14:43:01.012Z*

I should add that you can modify the default template deck layout that the Control Panel uses to include a CO-RE 96 waste. You can add the waste to the ML\_STAR2 or ML\_Starlet layout found in C:\Program Files (x86)\Hamilton\Config and save over the existing as a tpl:

[![image](images/2720_001_e8c98c07f031c62cd39104fbdd5bc6c8e62d7235_2_690x93.png)

image693×94 7.83 KB](images/2720_001_e8c98c07f031c62cd39104fbdd5bc6c8e62d7235_2_690x93.png "image")

---

## [Reply #5] Javier Aguay (@JavierA)
*Posted: 2024-01-12T09:42:26.933Z*

Thank you for your responses, both have been helpful. As you may have noticed, I am noob handling Venus 6, and the question was quite basic. It is true that the layout is not defined correctly. Additionally, in our setup, the waste is in an atypical location, so I had to edit this location following Eric’s steps.

---
