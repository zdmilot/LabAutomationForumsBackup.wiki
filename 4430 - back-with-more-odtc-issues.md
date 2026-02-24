# Back with more ODTC Issues!

- **Topic URL:** https://labautomation.io/t/back-with-more-odtc-issues/4430
- **Topic ID:** 4430
- **Total Posts:** 14

---

## [Question #1] Jackson (@HamiltonUser)
*Posted: 2024-08-27T18:37:23.460Z*

Alright everyone - need some help figuring out what in the world is going on with our ODTC now. We’re getting error messages related to repeated/concurrent commands being sent to the ODTC as soon as it attempts to initialize, and the trace suggests that it can’t connect to/get a response from the device IP address at all. The IP address we have in the method itself (and in all of the ODTC steps that ask for the IP) is the same as the IP address listed on the side of the device, so I’m not really sure what’s causing the issue. Any help would be appreciated

[![image](images/4430_001_281de247a03ddf4d3d2551ff891c129d10eb979a_2_690x86.png)

image1314×164 50.1 KB](images/4430_001_281de247a03ddf4d3d2551ff891c129d10eb979a_2_690x86.png "image")

  

[![image](images/4430_002_c3703d69fc8d51162866ee27d604547b215208c2_2_690x67.png)

image1436×140 11.4 KB](images/4430_002_c3703d69fc8d51162866ee27d604547b215208c2_2_690x67.png "image")

---

## [Reply #2] bowlineknot (@bowlineknot)
*Posted: 2024-08-27T19:01:23.197Z*

I wonder if you have to do initialize before you call get status.

---

## [Reply #3] bowlineknot (@bowlineknot)
*Posted: 2024-08-27T19:02:11.459Z*

Separately, Inheco has a program called “Device Manager” use that to connect to your ODTC and check that the IP address you’re using is correct.

---

## [Reply #4] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-08-27T19:20:59.383Z*

Hi [@HamiltonUser](/u/hamiltonuser) ,

What is the PC’s IP address?

Control Panel → Network and Internet → Network and Sharing Center → Ethernet Properties → Internet Protocol Version 4

![image](images/4430_001_1aaff8de97f2cd60c375016242cbef8d0846e1bb.png)

---

## [Reply #5] Jackson (@HamiltonUser)
*Posted: 2024-08-27T19:48:52.528Z*

It looks like there are two, there is both a wi-fi connection IPv4 address and an ethernet connection IPv4 address. As far as I can tell, the wi-fi connection is what the PC is using for internet access

---

## [Reply #6] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-08-27T20:00:57.584Z*

Hi [@HamiltonUser](/u/hamiltonuser) ,

The ODTC is the Ethernet connection IPv4.

---

## [Reply #7] Fernando (@FEPrecedeBio)
*Posted: 2024-08-28T14:45:21.402Z*

If you didn’t fix the IP on the ODTC and is using a DNS server, the ODTC may change address on reboot. The ODTC manual describes how to fix the IP address.

---

## [Reply #9] Jackson (@HamiltonUser)
*Posted: 2024-08-28T15:35:52.309Z*

Okay. I tried using the IPv4 address listed there, but continue to get the same error messages/abort reason as described in my original post

---

## [Reply #10] Jackson (@HamiltonUser)
*Posted: 2024-08-28T15:36:49.254Z*

I tried using the device finder as described in the ODTC manual to find the IP address of the device, but nothing comes up on the application when I boot the ODTC while having the device finder active.

---

## [Reply #11] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-08-28T15:58:05.152Z*

Hi [@HamiltonUser](/u/hamiltonuser) ,

The IP address on the computer needs to be the same subnet as the ODTC, but not exactly the same. For example:

Typically the ODTC IP is :**192.168.1.50**. This is the value that you use on the library to connect to the ODTC. The PC’s IP needs to be **192.168.1.##** where **##** is any number except for 50.

---

## [Reply #12] Nikolay (@Nikolay)
*Posted: 2024-08-30T09:39:20.898Z*

not sure if this would help, but I could never get our OTDC to work with the static IP recommended as 192.168.1.2 . It might have worked a while ago when ODTC was connected via the router but not since the router was ditched in favour of direct ethernet connection between ODTC and PC.

We managed to get PC and ODTC communicating using dynamic 169.254.###.## address. I can’t remember now where I got the actual numbers from - it would either be Windows network tools or one of the ODTC small apps. Google search says that 169.254 is a private IP address that the device automatically assigns itself when it can’t get a valid IP from the router’s DHCP. This approach worked for us, might be worth giving it a go?

The ethernet cable for direct connection should be a crossed cable, I think. Let me know if you want to try this, I will double check with out IT guru.

---

## [Reply #13] Pascal Houtzager (@Pascal)
*Posted: 2024-09-03T07:32:03.484Z*

There are a few tricks you can do to make the ODTC work on your network setup

At the controllerbox (That slim blue thingie) you can find a micro-SD slot, shutdown your ODTC and Pop-out the SD card and fine a PC that has a slot to read it. You can see the logfiles here too. Create a file with the following name “NetworkReset”

Put the SD back and bootup the ODTC. Your network settings are reverted.

From Hamilton you can get the ODTC manager, obtain this. Now look for the ODTC and check what the IP is. This can be done via the finder. You’ll either ind it in the 192.168 range or 169.254 range. Which is an address fromwindows that can be translated as “I give up, here have an address”.

Set your PC to be in the same subnet and give it an IP that is NOT the same, but similar. If you see 169.254.1.5 as an IP, give your PC the 169.254.1.55 or something. Reboot the ODTC for good measure and your PC. Now IP settings are set. However, it’s not a nice one. So open the ODTC manager again and set your IP settings to the ODTC you prefer (192.168.1.50) and for DNS you can leave it empty (We do not browse the internet on the ODTC anyway)

After this is done, wait a minute. Reboot your ODTC. Set your PC’s network back to the normal settings (Subnet of ODTC must be the same and IP must be in the same range)

Never have I ever failed in setting up an ODTC. And I did setup a minium of 40 the past years. It’s always network connection or IP miscommunicating.

---

## [Reply #14] Techhotline_INHECO (@Techhotline_INHECO)
*Posted: 2024-09-16T08:34:01.349Z*

@Hamilton user:  
I hope you solved your issue with our device. If not feel free to contact [techhotline@inheco.com](mailto:techhotline@inheco.com) and we can start solving your issues.  
Best Regards  
INHECO Techhotline

---

## [Reply #15] zachary.milot (@zachary.milot)
*Posted: 2024-10-28T15:29:27.258Z*

As most PCs have Auto-MDIX (Automatic Medium-Dependent Interface Crossover) capabilities, a cross cable is not needed, this is a great point though as most older systems did need a crossover cable to communicate as certain input output connection lines were switched in the RJ-45 (T-568B) pinnout standard…

TL;DR:  
No special ethernet/network cables are needed for direct connection to the PC!

---
