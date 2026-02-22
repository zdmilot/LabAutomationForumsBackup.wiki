# Sending a notification to user during error recovery on Vantage

- **Topic URL:** https://labautomation.io/t/sending-a-notification-to-user-during-error-recovery-on-vantage/3422
- **Topic ID:** 3422
- **Total Posts:** 5

---

## [Question #1] Nadia  (@kalomorich)
*Posted: 2024-04-12T13:33:38.258Z*

Is there a way to send an email/slack to user if the Vantage uses a automatic step recovery? For example, if there is insufficient liquid in the well and the error recovery is set to use Bottom for aspirations automatically. I want the user to get a notification with details (plate number, time, and the a warning that it used Bottom). Has anyone done this before? Any examples would be great!

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-04-12T13:55:58.449Z*

[@kalomorich](/u/kalomorich)

The best way to accomplish this specific behavior would be to parse the step data after aspiration (and dispense) to monitor for any automatically handled errors, and send an email using the HSLUtilLib library.

This post provides a detailed example of handling step data for error monitoring (within that post is also a link to an additional example):

![](images/3422_001_48.png)
[Increase Channel Height during cLLD error](https://labautomation.io/t/increase-channel-height-during-clld-error/2979/5) [Hamilton (Venus)](/c/hamilton-venus/7)

> Hi [@ninjasquad31](/u/ninjasquad31) and welcome to the forum!
> Custom error handling will be required to overcome this issue but as [@bowlineknot](/u/bowlineknot) mentioned, you can parse the return data from the aspiration step to set additional recoveries custom to the needs of each channel based on whether or not it encountered an error.
> Brief step data overview:
> Step return data can be used or a number of different ML\_STAR steps and capture a ton of useful tracking data for each sample/channel combination of an aspiration ste…

For programmatic sending of emails, check this post:

![](images/3422_002_48.png)
[HSLUtilLib Email Issue](https://labautomation.io/t/hslutillib-email-issue/1233) [Hamilton (Venus)](/c/hamilton-venus/7)

> Hi,
> New user here (both of the Hamilton Method Editor and of these forums), so apologies if this question has been answered somewhere else. One of the things I’m trying to do in my code is use the “SendEmail” command of the HSLUtilLib library; but whenever I try to run the simulation it gives me the following error:
> “Cannot send email. Root cause: “Failure sending mail.” (0x4c - 0xc - 0x0) (0x23 - 0x2 - 0x39)”
> From using the GetEmailAddressOfSender and GETSMTPServerHostName commands it seems …

Also present in the step data will be labware, position, and barcode data (if present). You can program the body of the email to contain whatever you wish.

Thanks.

-Nick

---

## [Reply #3] Nadia  (@kalomorich)
*Posted: 2024-04-25T16:31:16.543Z*

[@NickHealy\_Hamilton](/u/nickhealy_hamilton) Hey Nick, I read through all these examples and tried to do it but it’s not looking promising. Would you be able to help me if I provided the .pkg file?

---

## [Reply #4] Nat (@Nat)
*Posted: 2024-04-25T16:45:57.877Z*

Another option you can do if the email notification doesn’t work is use the Report File Store library to create a mapping report that includes what positions/plates used error recovery. That is, if only if you need to keep track of where it happened. I haven’t used it myself yet (although I will soon) but it looks pretty promising.

![](images/3422_001_1090_2.png)
[Making the Mapping File LIMS friendly](https://labautomation.io/t/making-the-mapping-file-lims-friendly/3394/5) [Hamilton (Venus)](/c/hamilton-venus/7)

> Hi [@cwehrhan](/u/cwehrhan) ,
> You can use the following library to create a Mapping Report using the step return values from the Aspirate and Dispense Steps.
> [Report File Store](https://download.hamiltonsupport.com/wl/?id=ioqYJkbWvQo05ARuH8zAQ7afNqfMdz5Q)
> [image]
> Pipetting Step
> Channel Used
> Asp Rack BC
> Asp Container BC
> Asp LabID
> Asp PosID
> Asp Volume
> Asp Status
> Asp Recovery
> Disp Rack BC
> Disp Container BC
> Disp LabID
> Disp PosID
> Disp Volume
> Disp Status
> Disp Recovery
> Pool Sample
> 1
> -----
> -----
> Cos\_96\_DW\_1mL\_0001
> A1
> 100.0
> No Error
> None
> -----
> -----
> Cos\_96\_DW\_1mL\_0001
> A12
> 100.0
> No Err…

---

## [Reply #5] Nick Healy (@NickHealy_Hamilton)
*Posted: 2024-04-26T16:09:45.442Z*

[@kalomorich](/u/kalomorich)

I have some follow up questions which will provide some necessary clarification to proceed with remote troubleshooting:

- What in particular isn’t working? Are you having issues with parsing step return data or are automatic emails not being sent?
- What type of mailbox did you set up for sending of automatic emails? If you are using an email address under your company’s domain you may need to work with your IT department to allow for exceptions if there is strict authentication.
- What version of VENUS are you using?

To be honest, I would recommend opting for [@Nat](/u/nat)’s suggestion of recording error data via the provided library, as this records any and all error data for automatic recoveries and will likely be easier to catalog than emails.

Thanks.

-Nick

---
