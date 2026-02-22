# CLLD not working with ABI PCR Plate

- **Topic URL:** https://labautomation.io/t/clld-not-working-with-abi-pcr-plate/1357
- **Topic ID:** 1357
- **Total Posts:** 32

---

## [Question #1] Starrif2263 (@Starrif2263)
*Posted: 2023-04-07T21:46:20.680Z*

Hello,  
I have encountered a strange behavior with ABI PCR plate (cat#N8010560). During aspiration, If the volume in the well is greater than 75uL, the channels have no issue detecting the liquid. However, when the liquid is 50 or below, the channels hit the bottom of the plate and throw a liquid level not detected error, during the aspiration. The issue was really isolated to this PCR plate. The plate is made of polypropylene, so it should be not be any issue with conductance. I am trying to aspirate 25ul out the 50ul.

Anyone has encountered an issue using these plates?  
Thanks,

---

## [Reply #2] Dominik Buchner (@dominik.b)
*Posted: 2023-04-08T07:07:10.730Z*

Hi there,  
in the manual it says:  
![image](images/1357_001_810ce9ba564785c24fc009c8e81bb61de6db9ef0.png)

So your volume is close to the detection limit. What I’d try to do: Increase the sensitivity or, if this does not help customize your error handling in case the liquid is not detected so that the aspiration is done at the bottom of the tube.

best  
Dominik

---

## [Reply #3] Kalpesh Gupta (@Kalpesh)
*Posted: 2023-04-08T18:02:20.791Z*

we had the similar situation. we just wrote a new defination which can detect till 20ul. if you want i am happy to share that.

---

## [Reply #4] Starrif2263 (@Starrif2263)
*Posted: 2023-04-08T19:56:35.841Z*

Thanks Kalpesh,  
If you dont mind sharing that would be great. I played with the definition and did not manage to get it to work yet.  
Cheers,

---

## [Reply #5] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2023-04-10T15:02:55.870Z*

Hi [@Starrif2263](/u/starrif2263),

What kind of carrier is the PCR plate sitting on? If it’s on one of the grey-tabbed carriers, it is likely that the bottom of the wells aren’t making contact with the metal plate. This is a known possibility which varies from labware to labware depending on the height difference between the bottom of the well and the bottom of the plate. This lack of contact decreases the effectiveness of cLLD, requiring increased sensitivity in the pipetting commands. Alternatively, you can move the PCR plate to one of our PCR carrier positions or put a metal plate adapter/chilling plate underneath the PCR plate for improved performance.

Thank you,  
Dan

---

## [Reply #6] Starrif2263 (@Starrif2263)
*Posted: 2023-04-11T00:44:29.074Z*

Hi Dan,  
Thanks for the suggestion.  
I am not using any of the PCR support base. I used a regular 96 corning plate as a plate holder for the half skirted ABI plate. I have also used a 3D printed holder for the same ABI plate. In both cases, I am noticing the same cLLD issue with either holder. But may be a metal holder will be more effective at establishing the conductance. I will give it a trial.  
Thank again,

---

## [Reply #7] Kaitlyn (@ScottK)
*Posted: 2023-04-11T16:39:14.486Z*

I’d like to see this, too! I’ve encountered the same issue before and couldn’t change it to detect with less volume

---

## [Reply #8] Kalpesh Gupta (@Kalpesh)
*Posted: 2023-04-13T01:03:28.024Z*

Hello All,

It seems i can not attach the defination here. let me know if there is any other way to share the files.

---

## [Reply #9] Starrif2263 (@Starrif2263)
*Posted: 2023-04-13T01:17:23.241Z*

Hi Kalpesh,  
Can you attached screenshots? Or you can add the rack an container in the folder that Eric created for users on this forum to share files.

![](images/1357_001_a655ddcdf9c0b9b1ed48a2d997a607482c5b2c35.png)
[Hamilton](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=User%20Created%20Content&mode=grid)

![](images/1357_002_folder.svg)

### [Lab Automation Forums » User Created Content](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=User%20Created%20Content&mode=grid)

Cheers,

---

## [Reply #10] Anatoly Myaskovsky (@thetoly)
*Posted: 2023-04-13T16:54:54.108Z*

is the error liquid not detected or insufficient volume? I’ve had success with changing well definitions when encountering insufficient volume errors…especially v-bottom and pcr plates changing the lower segment by increasing the lower diameter really helped out with detecting sufficient volume to then do an aspirate.

---

## [Reply #11] Mykle (@NuggetScientific)
*Posted: 2023-04-14T13:35:33.829Z*

All good points:  
Make sure wells are touching a metal plate  
Adjust the cLLD sensitivity  
Tips for 3D printing, use a conductive filament.

[amazon.com](https://www.amazon.com/Reprapper-Electrically-Conductive-Filament-Printer/dp/B0B7C685BW)

![](images/1357_001_aa375d801c4961591faaef34f53e7ba884144dfd_2_487x500.jpeg)

### [Amazon.com: Reprapper Conductive PLA Filament 1.75mm (± 0.03mm) 2.2lb (1kg) for...](https://www.amazon.com/Reprapper-Electrically-Conductive-Filament-Printer/dp/B0B7C685BW)

RepRapper Conductive PLA is a resistor for LEDs and interacts with touch capacitive devices plus supports ESD applications. It could sticks well to the build plate. So you could enjoy a reliable conductivity, printability, and availability printing...

Could be on the hardware side:  
cLLD sendor  
cLLD bronze cable could be damaged or dirty or old  
the washer could be dirty

If all 8 are failing, its not likely the hardware.

when you sort it out, definatly share the solution!

---

## [Reply #12] Kaitlyn (@ScottK)
*Posted: 2023-04-18T20:43:11.161Z*

how much would you increase the inner diameter?

---

## [Reply #13] Anatoly Myaskovsky (@thetoly)
*Posted: 2023-04-19T16:01:02.061Z*

completely depends on the labware, the volume remaining physically in the plate, the dead volume for the aspiration, the aspiration offset if there is one once liquid is detected. I experimented with my case and found that increasing by 4-5mm achieved the results I was looking for, but each case will be different.

---

## [Reply #14] Florian Werner (@Florian)
*Posted: 2023-04-20T10:10:31.113Z*

What is important to know is, what the goal of the application is and what volume you would like to aspirate from the available. I have recently gone down the rabbit hole to optimize detection, liquid following, dead volume and the like.  
Several things I have learned in the process:  
-the volume calculation is completely unreliable. Thus an “insufficient” error may be thrown, that is not in any way justified.  
-Liquid following will routinely not be fast enough in conical wells.  
-The immersion depth of the tips does reduce the calculated available liquid. You can virtually set the labware lower but avoid crashes with setting the “maximum pipetting height” accordingly.  
-the liquid level height is what I am now working with. I will handle the error according to the detected height. As long as I know from measuring, that the volume is sufficient, I will ignore the error and just aspirate from bottom.  
-I have set up a test method where small amounts of liquid are removed and the liquid level measured. This enables to measure the true available volume. If anyone would like to have it, just let me know.

---

## [Reply #15] Kaitlyn (@ScottK)
*Posted: 2023-04-26T00:58:57.675Z*

![](images/1357_001_743_2.png) Florian:

> -the liquid level height is what I am now working with.

Yeah that would be really great to check out and I can see it being really useful. I’m interested ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #16] Florian Werner (@Florian)
*Posted: 2023-04-26T14:51:50.606Z*

Sure, I’d rather share via e-mail.

---

## [Reply #17] Florian Werner (@Florian)
*Posted: 2023-08-09T11:20:11.603Z*

We had a similar problem using 3D-printed adapters. I will check conductive filament as well. But the quick fix was so stupid that it worked: aluminum foil. I’ll make it prettier, as this was a proof of concept, but the effect is remarkable.  

[![IMG_2846](images/1357_001_7ca33865540152fc2c84608189be2e58a429ff07_2_375x500.jpeg)

IMG\_28461920×2560 210 KB](images/1357_001_7ca33865540152fc2c84608189be2e58a429ff07_2_375x500.jpeg "IMG_2846")

---

## [Reply #18] Evan (@evwolfson)
*Posted: 2023-08-09T12:45:37.552Z*

Does the foil extend down to the deck or is just wrapping the nests where the plates sit?

---

## [Reply #19] Florian Werner (@Florian)
*Posted: 2023-08-09T12:49:21.141Z*

It connects the surface to the aluminum of the support - thus it probably creates a connection between the deck and the outside bottom of the wells. In my test I had 22 detection errors (no liquid detected) without the foil and zero using it.

---

## [Reply #20] Bradley Bare (@BirdBare)
*Posted: 2023-08-11T22:27:36.762Z*

This is amazing and so simple! I gave up on low volume LLD long ago but may return. What was the minimum volume you could use LLD. Or did you stick with 50uL?

---

## [Reply #21] Florian Werner (@Florian)
*Posted: 2023-08-14T06:22:11.417Z*

I was surprised as well. In my case the plates contain around 100 µl of samples for qPCR. With our new adapters that ensure more precise placement we unfortunately experienced the described issues detecting liquid, but only in one plate type of two that we use. I am still unsure about all the factors that influence conductivity.  
Carrier material is clearly one of them, further I think that the radius of the well and the shape of the bottom (smaller and V-bottom in the problematic plate) seem to play a role.  
It’s quite nebulous and I will dig deeper, but for now I have a way to resolve my issues.

---

## [Reply #22] Florian Werner (@Florian)
*Posted: 2023-08-21T14:49:36.802Z*

Today I compared 3 different adapters (conductive material, nonconductive and non-conductive painted with aluminium-spraypaint) with a range of volumes between 20 µl and 120 µl and “very high” as well as “high” cLLD sensitivity.

Turns out, that the conductive material is substantially better in that I successfully detected 8/8 40 µl wells at high and very high sensitivity whereas both other adapters fail at some of the same wells. The aluminium paint unfortunately has only minor advantage besides cool looks.

The plate I used is from PlateOne, a [semi deep 500µl storage plate](https://www.starlabgroup.com/en/product/0-6-ml-96-deepwell-plate-round-wells-with-conical-bottoms-e2896-0600.html).  

[![Adapters](images/1357_001_83ad554ad80133c2cbb9aa22224113bf99a75ca8_2_375x500.jpeg)

Adapters1512×2016 293 KB](images/1357_001_83ad554ad80133c2cbb9aa22224113bf99a75ca8_2_375x500.jpeg "Adapters")

---

## [Reply #23] Thomas  (@tbever)
*Posted: 2023-08-23T04:11:14.311Z*

[@Florian](/u/florian) I’ve been going down the same rabbit holes the past couple of weeks. I would be curious to try your test method. Would you be willing to share it?

---

## [Reply #24] Florian Werner (@Florian)
*Posted: 2023-08-23T08:05:18.971Z*

Hi [@tbever](/u/tbever) sure, I have prepared the package file. You can of course adjust everything to your system and could e.g. also aspirate a certain volume from the source and discard it and then retest the liquid level. This done over a loop will give you a very nice curve of the actual volume and will thus circumvent any issues of the Star calculating it wrongly.

Unfortunately I don’t know if there’s a way to upload the files to the forum - thus I have used swisstransfer: [SwissTransfer - Envoi sécurisé et gratuit de gros fichiers](https://www.swisstransfer.com/d/b1250593-8873-42ab-9934-9ec301b5d9d3)

---

## [Reply #25] Thomas  (@tbever)
*Posted: 2023-08-23T23:25:32.852Z*

Hi [@florian](/u/florian). Thank you for sharing that. For some reason I am missing the “HSLDlgLib.hsl” library. Would you happen to know where I can find that?

---

## [Reply #26] Florian Werner (@Florian)
*Posted: 2023-08-24T06:27:12.690Z*

Hi Thomas, because I have extracted this test method from a full PCR setup method, there are several libraries that are remnants from that but that aren’t used in this method. You can just remove said library, as it just includes additional dialog features.

---

## [Reply #27] Gareth Price (@Gareth)
*Posted: 2023-08-24T08:38:28.384Z*

Interesting! Where did you get the adaptors from?

---

## [Reply #28] Florian Werner (@Florian)
*Posted: 2023-08-24T09:11:55.226Z*

We had them designed and 3D-printed for us according to our specifications. In the end an adapter is just a plate with a rim and 4 holes for screws.

---

## [Reply #29] Gareth Price (@Gareth)
*Posted: 2023-08-24T10:19:57.002Z*

Makes sense, thanks! I think I’ll need to find a UK company that can make the conductive metal adaptor for us… That’s not 3d printed is it?

---

## [Reply #30] Austin Crithary (@acrith)
*Posted: 2023-08-24T13:45:17.427Z*

Unrelated to the topic here but it looks like you have some 3d printed tube carriers there. Are these autoload-able? Would you be willing to share drawings/model files?

---

## [Reply #31] Florian Werner (@Florian)
*Posted: 2023-08-24T14:50:47.129Z*

[@Gareth](/u/gareth) The conductive filament seems to be just fine. No need to go more expensive. 3D printing metal, while possible, seems to be much more expensive than CNC aluminium. There are services for the latter from your standard STP-file, I have inquired prices from [Get instant CNC machining, 3D printing & sheet metal fabrication quotes - Protolabs Network](https://www.hubs.com/manufacture/) but haven’t ordered anything. I can hook you up to our 3D-Design person, if needed - he also does the conductive 3D printing. We are from Germany, so close by.

[@acrith](/u/acrith) Actually, no, those aluminium inserts are available directly from Hamilton to be able to use 2 ml tubes (e.g., Eppendorf or Sarstedt) on the 32 position 1T tube carrier.

---

## [Reply #32] Thomas  (@tbever)
*Posted: 2023-08-25T17:30:56.648Z*

Ah, I see. Thanks for making that clarification. I’m hoping I can get it a try the next time I have access to the instrument.

---
