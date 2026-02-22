# Corrupt configuration file (vstar.cfg)

- **Topic URL:** https://labautomation.io/t/corrupt-configuration-file-vstar-cfg/4739
- **Topic ID:** 4739
- **Total Posts:** 3

---

## [Question #1] zachary.milot (@zachary.milot)
*Posted: 2024-10-20T16:20:18.787Z*

Has anyone experienced these type of errors/been able to correct them easily?  

[![09892u9_90uj](images/4739_001_c23c108903a912699c0e34f890c20dca848b1919.jpeg)

09892u9\_90uj815×390 19.6 KB](images/4739_001_c23c108903a912699c0e34f890c20dca848b1919.jpeg "09892u9_90uj")

This appeared seemingly out of nowhere upon system restart and is appearing at syntax check for all methods including built in methods and known working methods.  

[![IMG_5274](images/4739_002_b10517c2f1ac18160cfd86625a4eea48a5fc770a_2_647x500.jpeg)

IMG\_52741179×911 179 KB](images/4739_002_b10517c2f1ac18160cfd86625a4eea48a5fc770a_2_647x500.jpeg "IMG_5274")

---

## [Reply #2] Kalpesh Gupta (@Kalpesh)
*Posted: 2024-10-20T22:06:19.594Z*

Did your company changed SQL settings on the computer?

---

## [Reply #3] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-10-21T15:33:50.921Z*

Hi [@zachary.milot](/u/zachary.milot)

These are two separate issues:

If there was a forced restart while VENUS was actively running (or a power interruption to the PC) then required files used at either edit time or run time can be corrupted when improperly closed. If you can post your VStar.cfg I can take a look to see if the issue is recoverable, otherwise the software may require a repair. To provide instruction I would need to know what version of software you are running.

The second issue is an inability for run control to connect to the VENUS SQL server and establish a run database. For further instruction and insight, I would check out the following posts:

![](images/4739_001_1720_2.png)
[Venus 4, Installation .NET Framework](https://labautomation.io/t/venus-4-installation-net-framework/1526/8) [Hamilton (Venus)](/c/hamilton-venus/7)

> See below for pertinent materials. These and other materials can be found in the [Lab Automation Forum folder](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2).
> [SQL Server Database Manual Installation](https://download.hamiltonsupport.com/wl/?id=RtbHB6V8K01WXgBsmYIYYqiIMMnHnRJF)
> [Quick Guide - Prepare Vector Database](https://download.hamiltonsupport.com/wl/?id=tS3ZF1xFwdJqxzf3RLsRShOo09vsvAEb)
> [Quick Guide - VENUS Reinstallation and Upgrades](https://download.hamiltonsupport.com/wl/?id=H1jkDBhIEVUSBXlfVpiYxNfSoXpRzmgK)

![](images/4739_002_48.png)
[Vector Database connection issue](https://labautomation.io/t/vector-database-connection-issue/1534/3) [Hamilton (Venus)](/c/hamilton-venus/7)

> The first thing I would try would be re-preparing the Vector database server. Sometimes this will clear SQL server related issues on installations that have been active for some time.
> [[image]](images/4739_003_528573b777419abce37d09a697f02995599c6d9e.png "image")
> If you are using an administrator level account, you should be able to use a trusted connection.
> Hopefully this resolves it.
> -Nick

Thanks.

-Nick

---
