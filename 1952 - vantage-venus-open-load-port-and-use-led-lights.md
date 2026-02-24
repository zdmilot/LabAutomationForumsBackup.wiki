# Vantage/Venus - open load port and use LED lights

- **Topic URL:** https://labautomation.io/t/vantage-venus-open-load-port-and-use-led-lights/1952
- **Topic ID:** 1952
- **Total Posts:** 14

---

## [Question #1] qtime (@qtime)
*Posted: 2023-08-04T14:17:45.033Z*

Hi guys,

running a Vantage here with Venus 4. No autoloader/barcode reader.  
Does anybody know what the command is like or how to open/close the loading port?  
I can only open it when the device is turned off and close it the same way or during initializing. Instinct did offer a command to open/close the door but that probably was the only function working in Instinct so that does not really help.

Actually there was one more thing working with Instinct: LEDs. Does anybody know how to make use of the internal LEDs during a protocol run in Venus? This worked without input with Instinct but I struggle finding any command for this with Venus.

Thanks for your help!

Q.

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-08-04T15:54:33.684Z*

Could you please direct message me your instrument serial number so I can check some configuration details?

Thanks.

-Nick

---

## [Reply #3] qtime (@qtime)
*Posted: 2023-08-05T07:13:56.085Z*

Hi Nick,

would love to do so but I’m missing the PM function on your profile. Maybe this is because my account is brand new… I’ll contact staff. Feel free to hit me up with a PM yourself (I can see them) and I’ll respond with the serial.

Thanks!

Q.

*edit* ok, contacting staff would have been via PM as well. I’ll make a new thread for this somewhere else */edit*

---

## [Reply #4] Bradley Bare (@BirdBare)
*Posted: 2023-08-06T23:09:00.460Z*

It’s just the lock/unlock command. Unlock will open the loading tray and lock will close it.

---

## [Reply #5] qtime (@qtime)
*Posted: 2023-08-07T07:33:54.787Z*

Hi BirdBare,

I tried that already and it did not work. It actually simply skipped that step and the protocol ran the same with and without this command.

---

## [Reply #6] Bradley Bare (@BirdBare)
*Posted: 2023-08-07T14:25:21.249Z*

I’ve never had an issue there so I apologize. It may be configuration issue causing the commands to not work.

For the lights you need the VOV\_Lights library. Send me a message and I will share it with you ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

---

## [Reply #7] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-08-09T13:42:49.626Z*

Hi all,

I uploaded the [VANTAGE library lights library](https://download.hamiltonsupport.com/wl/?id=Mo84mJmaa0ZiSVJjilbzX47ByPEf6A5F) to the file repository. It contains the following commands:

![image](images/1952_001_c49f71ba3d79ae6e84a552077182ac491ccdf7a3.png)

Thank you,

-Eric

---

## [Reply #8] hoai nguyen (@chips-a-hoai)
*Posted: 2023-08-09T19:49:14.387Z*

Will the lights reset if the system encountered an error?

---

## [Reply #9] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-08-09T20:25:43.767Z*

If you are using VENUS 5/VoV rev T, or VENUS 6 for VANTAGE, you have a configuration option to use default light settings for the pipettor LEDs. This will set the light colors automatically based on run status, including error.

[![image](images/1952_001_c253562ab5da462313246ac666420415a859ab36_2_690x215.png)

image1041×325 85.4 KB](images/1952_001_c253562ab5da462313246ac666420415a859ab36_2_690x215.png "image")

The custom lights library Eric linked can be used set the lights programmatically. If you use custom light commands from this library in conjunction with default light settings, I believe your custom light setting will be overridden on error, or other run status changes.

If you leave default light settings off in system config editor, the lights will behave only as you program them to.

Thanks.

-Nick

---

## [Reply #10] hoai nguyen (@chips-a-hoai)
*Posted: 2023-08-09T20:47:24.878Z*

Is there a way to keep both? e.g. Have a custom light, but when there is an error, have the error light (blinking red) and changes it back to custom light once the error has been resolved?

---

## [Reply #11] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-08-09T21:24:48.338Z*

You can have both, but you’d just need to program in more custom light commands. You should be able to set the custom light command right after a step (load carrier, pipette, etc.) so if the step errors, it would turn red by default, but then when you continue it would execute the custom light command.

My recommendation though would be to use the default setting for VENUS 6. Save the custom lights for the demos for investors or during the holidays. ![:wink:](https://labautomation.io/images/emoji/twitter/wink.png?v=12 ":wink:")

---

## [Reply #12] Bradley Bare (@BirdBare)
*Posted: 2023-08-11T22:22:44.859Z*

Thanks for that Eric. There should be another library that allows for even more control of the lights. I thought it was called VOV\_Lights. Can you upload that as well?

---

## [Reply #13] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-08-14T12:35:02.262Z*

Oh right, yes there is! Christian, our trainer at the Franklin, MA site authored the [VOV\_Lights method/library](https://download.hamiltonsupport.com/wl/?id=RxBYKUE8vpjOMWqg67Yroiu4ekyIKLhI).

---

## [Reply #14] Bradley Bare (@BirdBare)
*Posted: 2023-08-14T14:18:36.715Z*

Yay thank you so much!

---
