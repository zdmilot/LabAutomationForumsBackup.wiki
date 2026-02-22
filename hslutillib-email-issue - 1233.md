# HSLUtilLib Email Issue

- **Topic URL:** https://labautomation.io/t/hslutillib-email-issue/1233
- **Topic ID:** 1233
- **Total Posts:** 21

---

## [Question #1] tarun.chapman (@tarun.chapman)
*Posted: 2023-03-16T10:52:16.660Z*

Hi,

New user here (both of the Hamilton Method Editor and of these forums), so apologies if this question has been answered somewhere else. One of the things I’m trying to do in my code is use the “SendEmail” command of the HSLUtilLib library; but whenever I try to run the simulation it gives me the following error:  
“Cannot send email. Root cause: “Failure sending mail.” (0x4c - 0xc - 0x0) (0x23 - 0x2 - 0x39)”  
From using the GetEmailAddressOfSender and GETSMTPServerHostName commands it seems that there is an email address and SMTP server available for it to use, but I’m a bit stumped as to what else I need to change?

Any help would be greatly appreciated  
Thanks  
Tarun

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-03-16T14:04:21.597Z*

[@tarun.chapman](/u/tarun.chapman) - The default values for sender address and SMTP server used by the HSLUtilLib email functions are set via the system configuration editor. The same library also has commands that can overwrite these values from default, if desired.

The config editor can be accessed from the method editor and run control toolbars:

![image](images/1233_001_8ee39b40c6cfa0e952ac8c3dc42166163f517b74.png)

Or you can launch it directly from the Hamilton Bin folder of your VENUS install:  
![image](images/1233_002_49370a4c2a8f0098147058123a11c3b2680f70da.png)

In the system settings section, you will find the email configuration settings:  
![image](images/1233_003_3668c9a3c35846bf228b5a3aa34bdd0002c7ee06.png)

Admittedly, the currently available configuration options are not sufficient for sending emails to/from servers requiring SSL encryption and SMTP port configuration (like gmail), in addition to standard user authentication. However, this will be remedied in VENUS 6, which will allow for more configuration options and should allow for the ‘SendEmail’ command of the HSLUtilLib to function with such servers.

In the meantime, there are workarounds available that use custom libraries to mimic the function of ‘SendEmail’, but which use more parameters for server configuration. If interested I can follow up.

-Nick

---

## [Reply #3] Gareth Price (@Gareth)
*Posted: 2023-03-16T14:49:48.935Z*

Great to hear about the improvements to email sending in VENUS 6, Nick.  
Is there a list of back-end/developer improvements in VENUS 6 anywhere? Not the stuff like a reskinned operator UI, but the deep-dive programmatic stuff.  
I’ve already signed up for the webinar on the 30th.

---

## [Reply #4] tarun.chapman (@tarun.chapman)
*Posted: 2023-03-16T15:08:03.281Z*

Hi Nick,

Thanks for the quick and informative reply. I’ve had a look at the configuration options and they all seem to be as they should but I’m still getting the error; I can only assume that the server I’m trying to send from requires the SSL encryption or something along those lines, which I don’t have a way of fixing.

I hadn’t heard about Venus 6 actually - when is it planned to be released, and will it be compatible with the Hamilton Microlab Star, which is the machine I currently have access to?

And yeah, any custom libraries that could mimic the function but get around the issues I’m having would be greatly appreciated.

Thanks again  
Tarun

---

## [Reply #5] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-03-16T15:16:39.230Z*

Check out this post in another thread for more info on the new VENUS:

<https://forums.pylabrobot.org/t/hamilton-slas-2023-info/1118/10?u=ericsindelar_hamilton>

---

## [Reply #6] tarun.chapman (@tarun.chapman)
*Posted: 2023-03-16T15:22:04.127Z*

Ah thats very informative thank you. Provided I do end up being able to use it on my machine, that looks like it has a lot of very useful and QoL features (especially a potential ctrl + z!).

---

## [Reply #7] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-03-16T15:23:07.585Z*

There is no Undo feature for the next release as far as I know, unfortunately. It will be compatible with your STAR platform.

---

## [Reply #8] tarun.chapman (@tarun.chapman)
*Posted: 2023-03-16T15:25:29.772Z*

Darn, I’ll have to wait for Venus 7 for that. Just out of interest, is there a particular reason it hasn’t been added?  
Good to know. I’ll look forwards to getting the chance to play around with the software as soon as I can get my hands on it.

---

## [Reply #9] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2023-03-16T15:42:48.523Z*

The feature was never developed - I don’t have more insight on it. I can confirm it is planned for future releases though.

In the meantime, Save and Save As often and use the Disable Steps functionality instead of deleting commands in your method. So, you can make a copy of the commands you want to edit, disable the older commands, and when the newer commands look good, you can safely delete the older ones.

---

## [Reply #10] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-03-16T17:59:32.350Z*

Hi Tarun,

As you mentioned, it is likely a security setting. Some servers require a different SMTP port as well. 25 is used by default, but some servers require 587 or 465, which may also be contributing to the error.

Below is a link to a custom library that facilitates ending emails via VENUS, through servers requiring various levels of security and encryption. Just paste the extracted folder from the zip into your Library folder.

[SendEmail\_SMT](https://download.hamiltonsupport.com/wl/?id=BUJ9RMEvoGSh9MnUzRzaaIfzpkHkR6Yk)

Using a Gmail account to send automatic emails is a popular implementation in the VENUS universe, so I am going to demonstrate and example tailored specifically for that. Of course, there are highly varying IT restrictions out there, so your company may require use different email server. In that case, I would google the various server requirements.

Set up a Gmail account and use the following instructions to enable the mailbox to be accessed by third party applications. This will generate the password used for authentication.

<https://wpmailsmtp.com/gmail-less-secure-apps/>

Example screenshots:  
![image](images/1233_001_59294390aeef5fda31460bbe292fa085c5ca7459.png)  

[![image](images/1233_002_7742e44447f7d1316320f06e6adfcaae83d84b17.png)

image768×290 8.4 KB](images/1233_002_7742e44447f7d1316320f06e6adfcaae83d84b17.png "image")

If your team standardizes on a shared email account to use use for auto emails, the highlighted variables can be written into a modified version of the library (or pulled from the configuration or a file), to cut down on the number of required parameters. This would result in only needing parameters for recipient, subject and body (which would emulate the Util::SendEmail function).

-Nick

---

## [Reply #11] tarun.chapman (@tarun.chapman)
*Posted: 2023-03-20T11:08:55.753Z*

Hi Nick,

Apologies for the delay in getting back to you. I’ve done as you recommended and installed the SendEmail library and tried to set it up as you suggested, however, it simply gives me the error of “message couldn’t be sent”; I’ve tried using the different SMTP server port numbers and it does nothing either. I’m not sure exactly what in the process is going wrong…

Sorry again  
Thanks  
Tarun

---

## [Reply #12] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-03-20T13:29:52.087Z*

[@tarun.chapman](/u/tarun.chapman) - I can’t really provide much further support without a pkg of the method you are using to attempt to have VENUS send emails, however you would need to remove the password using before sharing, which is a grey area at best for supportability.

For the new GMail account you set up for this purpose, did you enable emails to be sent via 3rd party applications, which generates a specific 16 character password to be used through VENUS?  

[![image](images/1233_001_59ad52bdf5acc2650a45c20b2ca7f6fbbf99fc85_2_690x372.png)

image1019×550 86.9 KB](images/1233_001_59ad52bdf5acc2650a45c20b2ca7f6fbbf99fc85_2_690x372.png "image")

Also, ensure all your parameters for the custom SendEmail function are of type string. Ex “2” instead of 2 for authentication type.

-Nick

---

## [Reply #13] tarun.chapman (@tarun.chapman)
*Posted: 2023-03-20T13:55:14.397Z*

Hi Nick,

No worries, you’ve already been incredibly helpful. I did generate the password for venus yes, and all my parameters are set to strings. I’ll keep troubleshooting and see if I can find the root of the issue.

Thanks again  
Tarun

---

## [Reply #14] cbcbcbc (@cbcbcbc)
*Posted: 2023-05-17T15:12:55.043Z*

[@tarun.chapman](/u/tarun.chapman) were you able to find the cause of your issue? I’m trying to use Nick’s smt and get a “Message processed OK” in the trace, but nothing is coming through

---

## [Reply #15] tarun.chapman (@tarun.chapman)
*Posted: 2023-05-17T15:15:44.008Z*

Hi, sorry to say that I never solved the issue as I was forced to move on to other stuff ![:frowning:](https://labautomation.io/images/emoji/twitter/frowning.png?v=12 ":frowning:") if I do come back to it and find a solution I’ll be sure to let you know, and if you find one then it’d be great to hear it.

---

## [Reply #16] cbcbcbc (@cbcbcbc)
*Posted: 2023-05-19T13:45:21.286Z*

I’ve been trying for a while with our IT people but haven’t been able to get there. I note that the hsl passes the parameters to a VBS script that point to some microsoft schema URLs which look like they might be dead, and MS says they’re no longer maintained. I’m able to send emails with C# and python - if I can kludge something together I’ll post it here

---

## [Reply #17] hamza zahid (@hamza.zahid)
*Posted: 2023-05-20T08:44:58.412Z*

Regarding the error message you’re encountering with the “SendEmail” command of the HSLUtilLib library, there are a few potential reasons for this issue. Here are some troubleshooting steps you can follow:

1. Verify email server settings: Ensure that the SMTP server settings provided in your code are correct. Double-check the SMTP server hostname, port number, and any required authentication credentials (such as username and password). Contact your email service provider or IT department to confirm the correct SMTP server settings.
2. Check network connectivity: Ensure that the computer running the simulation has an active network connection and can access the SMTP server. Check for any firewall or network restrictions that may be blocking the outgoing email connection. Test the connectivity by manually sending an email from the same computer using a regular email client.
3. Check email account permissions: Confirm that the email account being used to send the email has the necessary permissions to send messages through the specified SMTP server. Some email providers may require additional configurations or account settings to enable SMTP access.
4. Test with a different email recipient: Try sending the email to a different recipient or to another email address you have access to. This can help determine if the issue is specific to the recipient’s email server or if it’s a broader issue with the email configuration.
5. Enable debug logging: Check if the HSLUtilLib library or your code has any options to enable debug logging or detailed error messages. This can provide more information about the specific cause of the failure, such as network errors, authentication issues, or email server responses.

If you’ve gone through these steps and the issue still persists, it’s recommended to consult the documentation or support resources provided by the HSLUtilLib library or contact the library’s support team for further assistance. They will have specific knowledge about the library’s functionalities and can help troubleshoot the issue more effectively.

---

## [Reply #18] Paul Czechowski (@paul_czechowski)
*Posted: 2025-01-10T13:21:15.902Z*

![](images/1233_001_48.png) tarun.chapman:

> Cannot send email. Root cause: “Failure sending mail.” (0x4c - 0xc - 0x0) (0x23 - 0x2 - 0x39)

Dear Nick,

Thank you very much for this information. We haven’t met yet, but we might soon. I am the new Automation Engineer at a biotech company. I am running Venus 6 and encountering the same errors as described, using the `HSLUtilLib` library. You mentioned there is now a remedy in Venus 6 to allow emailing—how do I do this now? Our lab staff would like an email after lengthy methods complete. I see there might also be an `HSLEmailUtilLib`, but I cannot find this script on my local Venus 6 install, it is not in `C:\Program Files (x86)\Hamilton\Library`, nor can be found anywhere else.

Thank you, Paul

---

## [Reply #19] Christina (@Christina)
*Posted: 2025-02-11T21:26:50.844Z*

[@EricSindelar\_Hamilton](/u/ericsindelar_hamilton) [@NickHealy\_Hamilton](/u/nickhealy_hamilton) Just leaving a note here to let you know that this thread helped me set up my email notifications. Thanks for the detailed explanations.

---

## [Reply #20] Paul Gabriel (@Paul.Gabriel)
*Posted: 2025-06-25T13:40:50.972Z*

I’m running into the same issue as [@tarun.chapman](/u/tarun.chapman) with trying to send SMTP emails. The HSLUtilLib function SendEMail fails to send and generates the same error, and the SendEmail submethod library states that it’s sent but I don’t receive anything in my inbox. I’m using an arbitrary email address with my org’s domain as the sender, and my own email address with my org’s domain as the recipient. The SMTP port I’m using is a standard port.

I’ve successfully sent emails using the SendEMail HSLUtilLib function from my virtual machine, but am not successful when trying to do so from the PC connected to my instrument. The only difference between the two is that the VM has had my org’s Windows license and build put onto it so that it can connect to my org’s domain, while the instrument PC doesn’t. Because of this, there are restrictive firewall policies put into place on the instrument PC, but my IT department has confirmed that SMTP should go through. I’m able to ping from the instrument PC to other PC’s, but I can’t ping to the instrument PC from other PC’s. Because the ping traffic goes through, shouldn’t SMTP go through too? I’m not an IT person at all so I’m a bit out of the water here.

I’m seeking help for what else I can try or for some success stories from folks who’ve went through a similar process. I really want emails to work for the operators so that they know when a run has finished or if there is an error requiring intervention, but I’m starting to think that this is a lost cause.

---

## [Reply #21] Paul Gabriel (@Paul.Gabriel)
*Posted: 2025-07-15T17:54:28.732Z*

Update on my post here. We finally got SMTP to work! Turns out this was a DNS-related issue and not to do with the FW. Hope this helps others who may be experiencing the same issue!

---
