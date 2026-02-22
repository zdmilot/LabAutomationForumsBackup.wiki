# Daily Maintenance, obtaining date and time

- **Topic URL:** https://labautomation.io/t/daily-maintenance-obtaining-date-and-time/6609
- **Topic ID:** 6609
- **Total Posts:** 19

---

## [Question #1] Pascal Houtzager (@Pascal)
*Posted: 2025-09-22T09:43:12.721Z*

Hello,

I am looking for a wait to retrieve the time and date for the last executed Daily/Weekly maintenance. Currently we enabled the flagging to “Mandatory” but I would like to provide a dialog to my users with an overview of the system health and for them a way to see in on go if this system is usable of needs maintenance.

Pascal

---

## [Reply #2] Automashe (@Automashe)
*Posted: 2025-09-22T15:44:25.897Z*

I’m not aware of a specific library that retrieves this info, but as part of your custom method init procedure you can use shell command to invoke the Hamilton.HxStarMainAndVerRun.exe, which will open the maintenance program. This program displays maintenance status/ last executed dates, result of maintenance etc.

---

## [Reply #3] Sorro (@Sorro)
*Posted: 2025-09-23T11:00:12.182Z*

You could use the latest HxUsbComm trace file and retrieve the C0AV entry. It will give you information for date and time (“vdYYYY-MM-DD HH:MM”) and also the state (“vs1/0” completed or not)

---

## [Reply #4] Huajiang Wei (@Huajiang)
*Posted: 2025-09-23T12:42:55.968Z*

To do this, I think you have to connect to STAR and communicate with STAR in your application. You can use COM object of Venus software to do this.

[![image](images/6609_001_7febff37034e98127e7339c0d2470d64c86975b5_2_345x187.png)

image1586×861 104 KB](images/6609_001_7febff37034e98127e7339c0d2470d64c86975b5_2_345x187.png "image")

  
We did thing of this kind before, we use C# to achieve this function (check maintanence date and status, perform maintanence), with following code

```
                    con = new HxUsbComm();
                    con.OnConnect += new _IHxProtocolEvents_OnConnectEventHandler(con_OnConnect);
                    con.OnDisconnect += new _IHxProtocolEvents_OnDisconnectEventHandler(con_OnDisconnect);
                    con.OnReceive += new _IHxProtocolEvents_OnReceiveEventHandler(con_OnReceive);
                    HxRegistry reg = new HxRegistry();
                    string cfgFile = "";
                    reg.InstCfgFile("ML_STAR", ref cfgFile);
                    HxCfgFile cfg = new HxCfgFile();
                    cfg.LoadFile(reg.ConfigPath + "\\" + cfgFile);
                    con.InitFromCfgFil(cfg);
```

In the OnConnect event, you can send firmware to STAR, inOnReceive event you will get response from STAR, with which you can get all the information you want.

```
        void con_OnReceive(object receiveInfo, int receiveCount)
        {
            replyStar = receiveInfo + "";
            _readEvent.Set();
        }
        void con_OnConnect()
        {
                replyStar = null;
                _readEvent.Reset();
                con.Send("C0RVid0102vo00");
                _readEvent.WaitOne(5000);
                if (!string.IsNullOrEmpty(replyStar))
                {
                    int index = replyStar.IndexOf("vd");
                    LastDailyMaintenanceDate = replyStar.Substring(index + 2, 16);
                    index = replyStar.IndexOf("vs");
                    int vs = int.Parse(replyStar.Substring(index + 2, 1));
                    DateTime dm = DateTime.Parse(LastDailyMaintenanceDate);
                }
       }
```

command for daily maintenance: C0RVid0102vo00  
command for weekly maintenance: C0RVid0102vo01  
command for preventive maintenance: C0RVid0102vo04

After get things you need, you must close the connection

```
                            con.OnConnect -= new _IHxProtocolEvents_OnConnectEventHandler(con_OnConnect);
                            con.OnDisconnect -= new _IHxProtocolEvents_OnDisconnectEventHandler(con_OnDisconnect);
                            con.OnReceive -= new _IHxProtocolEvents_OnReceiveEventHandler(con_OnReceive);

                            Marshal.FinalReleaseComObject(con);
                            con = null;
```

---

## [Reply #5] Pascal Houtzager (@Pascal)
*Posted: 2025-09-23T13:22:13.747Z*

Thanks for the suggestion [@Huajiang](/u/huajiang) [@Sorro](/u/sorro) and [@Automashe](/u/automashe) but those options Ive retrieved via a firmware command, the return from this command reflects the verification date and the status of verification.

---

## [Reply #6] Sorro (@Sorro)
*Posted: 2025-09-23T13:24:42.423Z*

Do you mind sharing this firmware command?

---

## [Reply #7] Pascal Houtzager (@Pascal)
*Posted: 2025-09-23T13:40:17.781Z*

[@Sorro](/u/sorro)

In STAR platforms : C0RV and it will return a string C0RVid0214er00/00vd2002-04-24 12:25vs1

What I do is that I look for vd and cut 16 chars from that, for vs I cut 1 char to the right. Giving me the information. See below screenshot

[![image](images/6609_001_242e6d4cde01b5a512824232495cc75639d5bf52.png)

image921×155 11.8 KB](images/6609_001_242e6d4cde01b5a512824232495cc75639d5bf52.png "image")

This \_InterpretFirmwareCommand looks like

[![image](images/6609_002_07cd274e17883ade68c7926581fec0a312460ee2_2_690x235.png)

image1120×383 39.7 KB](images/6609_002_07cd274e17883ade68c7926581fec0a312460ee2_2_690x235.png "image")

---

## [Reply #8] Sorro (@Sorro)
*Posted: 2025-09-23T13:42:43.310Z*

Sweet! That’s a handy command! Thank you!

---

## [Reply #9] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-09-23T13:57:02.799Z*

Hi [@Pascal](/u/pascal) ,

If you send parameter vo00, it will return the date, time, and state for Daily Maintenance. The numeric values for this parameter can be found within the system configuration editor under the Maintenance settings:

[![image](images/6609_001_e1ace3245f40c4fe18aa59e43bd2804914ec3a29.png)

image537×156 4.65 KB](images/6609_001_e1ace3245f40c4fe18aa59e43bd2804914ec3a29.png "image")

---

## [Reply #10] Pascal Houtzager (@Pascal)
*Posted: 2025-09-24T14:19:12.172Z*

That did the trick!

So there are 24 more values to obtain? Where can I find documentation about that?

---

## [Reply #11] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2025-09-24T14:35:23.097Z*

[@Pascal](/u/pascal) ,

The 24 values for vo are only there for additional maintenances to be added in the future. The only ones that will give you meaningful return values are the ones listed in system config editor under Maintenance Settings. Daily, Weekly, etc…

---

## [Reply #12] Pascal Houtzager (@Pascal)
*Posted: 2025-09-25T06:21:20.371Z*

Interesting! Thanks!

And it works like a charm here ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=14 ":slight_smile:")

[![image](images/6609_001_78c56dae94b2b111e8953bb28f79cec5d575ba7e_2_574x500.png)

image804×700 63.7 KB](images/6609_001_78c56dae94b2b111e8953bb28f79cec5d575ba7e_2_574x500.png "image")

Yes, one can argue that we can prevent this from happening by setting the flag to mandatory, however. this will not trigger <24 hours and <7 days and I don’t want my operators to launch a method with a system that is close to DM. Therefore I added also the remaining time. It calculates the time left in minutes for this action (In simulation it is a weird ass number anyway ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=14 ":slight_smile:") )

---

## [Reply #13] Evan (@evwolfson)
*Posted: 2025-09-29T14:24:58.494Z*

Looks great! I’d recommend changing the time units to hours and adding in some sort of warning threshold to reiterate your statement that operators should be hesitant to start a method when (for example) one hour remains until the system is technically overdue for weekly maintenance.

This makes me want to add something just like this to my systems as well. It’s a great visual sanity check and good data for logging regardless of user visibility.

---

## [Reply #14] Pascal Houtzager (@Pascal)
*Posted: 2025-10-01T06:37:16.895Z*

Hi [@evwolfson](/u/evwolfson) this is actually what I changed recently.

The general idea behind this is just a small nudge to the operator. Informing that the system is either in a correct state or needs some attention soon. If I want to do it really good, I should not allow the user to run within 5 hours of the ending of the timer because the longest process I run is 5 hours (the shortest 5 minutes).

---

## [Reply #15] Manuel (@Manuel)
*Posted: 2025-10-01T09:10:41.287Z*

[@Huajiang](/u/huajiang) Thank you for sharing your C# code with us.

I have a question. Could you please share the used library containing the class HxUsbComm?

Regards Manuel

---

## [Reply #16] Huajiang Wei (@Huajiang)
*Posted: 2025-10-01T12:00:48.168Z*

HxUsbComm and HxRegistry is the COM objects from Venus software. You add its reference in visual studio by selecting it in reference manager dialog.

[![image](images/6609_001_45b3db3727b0a07b99d921f52244245928af7166.png)

image1366×948 53.6 KB](images/6609_001_45b3db3727b0a07b99d921f52244245928af7166.png "image")

---

## [Reply #17] Ch4mundi (@Ch4mundi)
*Posted: 2025-10-07T13:05:42.996Z*

![](images/6609_001_1315_2.png) Huajiang:

> `int vs = int.Parse(replyStar.Substring(index + 2, 1));`

What´s this line for ?

---

## [Reply #18] Ch4mundi (@Ch4mundi)
*Posted: 2025-10-07T15:53:52.478Z*

Ah…it´s the Processed Status

---

## [Reply #19] Ch4mundi (@Ch4mundi)
*Posted: 2025-10-09T08:41:35.586Z*

I wrote a little Hamilton Commandline Utility in C# (.NET 9).

You can find it at [GitHub - Ch4mundi/Hamilton-Venus-Firmware-Utility: Send Hamilton Venus Firmware Commands and Receive Responses via Usb (using HXUSBCOMMLib.HxUsbComm)](https://github.com/Ch4mundi/Hamilton-Venus-Firmware-Utility) …

---
