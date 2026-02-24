# Strange Venus Error in Log

- **Topic URL:** https://labautomation.io/t/strange-venus-error-in-log/7112
- **Topic ID:** 7112
- **Total Posts:** 8

---

## [Question #1] Charlie (@Charlie)
*Posted: 2026-01-13T05:54:44.775Z*

Hello everyone, recently when my Venus is running methods, it frequently (roughly 70% of the time) starts cyclically reporting the same error in the log, as shown below. Error Message is Chinese, it means “It’s not allowed to operate when the object is closed”  

[![image](images/7112_001_1f15873fff8446240c99b996553ee9e0782e1115_2_690x369.png)

image1915×1025 248 KB](images/7112_001_1f15873fff8446240c99b996553ee9e0782e1115_2_690x369.png "image")

After this error occurs, the method can continue running, but it fails to terminate normally at the end and cannot be manually stopped.  
When I attempt to terminate it manually, the following message is displayed:  

[![image](images/7112_002_24ff361572b716168fc7c8fb3f1ef7567f15918d_2_690x368.png)

image1916×1022 261 KB](images/7112_002_24ff361572b716168fc7c8fb3f1ef7567f15918d_2_690x368.png "image")

I have to restart several relevant Hamilton services in Windows Services to force termination.

There are 6 Stars+ 6 computers in our laboratory, and this issue has occurred on 2 of the computers recently. The error also occurs when running in Simulation mode. We are using Venus 6.0.1, and the error still persists when trying to run via Hx Run Control. The operating system is Windows 11.

Please let me know if more information is needed.

---

## [Reply #2] Ortiz (@silvioo)
*Posted: 2026-01-13T13:38:42.352Z*

Looks like it is trying to run a set temperature command on the inheco but it might be set to simulation mode? Venus would know how to handle this so its odd.. Did you intend for the inheco to be set to simulation?

---

## [Reply #3] Charlie (@Charlie)
*Posted: 2026-01-14T05:14:12.220Z*

Thank you for your reply. I didn’t intentionally set the Inheco device to simulation mode, and this error occurs regardless of whether the device is in simulation or normal mode. In the meantime, we’ve also run tests and confirmed the error pops up both when the Inheco device is powered on and when it’s powered off. Additionally, this error also occurs when no Inheco-related methods are in use at all.

---

## [Reply #4] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2026-01-14T14:37:26.933Z*

Hi [@Charlie](/u/charlie),

The error you’re experiencing is likely due to a failed SQL connection, as denoted by the error code 0x800A0E78. This is supported by the following: the error occurs continuously throughout the method (SQL is updated with each pipetting step), occurs in instrument and simulation runs, causes methods to not end properly, resolves on restarting of Services, and started recently. That last item suggests that something was modified on the PCs (Windows Updates, security settings, etc.) which is interfering with the SQL server connection.

To start, try testing the SQL Database Connection in System Config Editor, then trying Preparing the Database. If both of those options fail, then I suggest reaching out to your IT department to investigate further, as they can help identify any recent PC modifications that may be causing this issue.

Let me know if you need instructions on checking/preparing the SQL Database.

Thank you,  
Dan

---

## [Reply #5] Charlie (@Charlie)
*Posted: 2026-01-15T05:14:00.112Z*

Hi [@DanHartman\_Hamilton](/u/danhartman_hamilton),

Could you please provide instructions on how I should check and prepare the SQL database?

Thank you

---

## [Reply #6] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2026-01-15T15:06:57.840Z*

Hi [@Charlie](/u/charlie),

Here are instructions to test the SQL connection and prepare the SQL Database. Note that Preparing the Server will delete any current runs stored in the Run History and Trace Viewer sections of the VENUS 6 GUI, as these are stored in the default Hamilton Vector Database. The trace and .mdf/.ldf files will still be available in their default folders, but they won’t be accessible through the GUI.

1. Access System Configuration Editor, either through the Tools menu of Method Editor or Run Control, or the System Tools menu of the VENUS 6 GUI  

   [![{6719B4F0-CAED-48BC-994A-D6EF25C21EAE}](images/7112_001_96940e6089d4f2f39da79d18ea0ef417ef1f32d0.png)

   {6719B4F0-CAED-48BC-994A-D6EF25C21EAE}286×114 3.48 KB](images/7112_001_96940e6089d4f2f39da79d18ea0ef417ef1f32d0.png "{6719B4F0-CAED-48BC-994A-D6EF25C21EAE}")
2. In System Settings of the System Config Editor, go to the Sample Tracking Settings section, click on the Vector Database connection setting, then click on the ellipsis button that appears on the right of the window of that row.

[![{EC2054FF-6917-4479-8D76-7E48992FB353}](images/7112_002_7c6ea8eb29b952ea4b072a6a0287ddf2cd439f22.png)

{EC2054FF-6917-4479-8D76-7E48992FB353}907×136 6.3 KB](images/7112_002_7c6ea8eb29b952ea4b072a6a0287ddf2cd439f22.png "{EC2054FF-6917-4479-8D76-7E48992FB353}")

3. In the window that pops up, there is a section called Tools with two buttons: Test Connection and Prepare Server. Start with Test Connection, which only requires clicking the button and waiting for a new window to pop up with a response.

[![{B766B9F8-1C0C-433B-8A9E-AFC421AB37CA}](images/7112_003_45d015fe09bac08cf2506fb2f02cdfd384541564.png)

{B766B9F8-1C0C-433B-8A9E-AFC421AB37CA}562×435 12.5 KB](images/7112_003_45d015fe09bac08cf2506fb2f02cdfd384541564.png "{B766B9F8-1C0C-433B-8A9E-AFC421AB37CA}")

4. If the response is “The connection has been successfully tested” then there is no need to Prepare Server, instead you’ll need to reach out to your IT to look into what might be causing the SQL connection issues at runtime. If the connection fails, then continue with the following steps to Prepare Server.
5. Open Task Manager, go to Services, and Stop the Hamilton.VENUS.WebAPI.Host service.  
   ![{283EFCFE-2651-4FEA-8D97-69C60F496C92}](images/7112_004_36e9c14d9c50d779d7ae864c0f6ccb9b3f17d705.png)
6. Return to the Vector Database Connection window and click on Prepare Server. In the window that pops up, leave all the defaults selected except for Trusted Connection, which should be switched to Yes. Click OK, then Yes. If the response is “The server has been successfully prepared” then Start the Hamilton.VENUS.WebAPI.Host service and perform some test runs to see if the error has cleared. If the error continues, then reach out to IT to look into other potential causes. If preparing the server fails, then continue with the following steps.  

   [![{2D150361-C4E5-4979-9AE5-995DA5038D17}](images/7112_005_ce035eb710f6cd088890aaca386be9182c64109e.png)

   {2D150361-C4E5-4979-9AE5-995DA5038D17}356×405 10.3 KB](images/7112_005_ce035eb710f6cd088890aaca386be9182c64109e.png "{2D150361-C4E5-4979-9AE5-995DA5038D17}")
7. Retry Prepare Server, but leave Trusted Connection set to No and input the following username/password:

- Username: sa
- Passowrd: P@ssWord:DB@^VENUS#6

8. If preparing the server still fails with these credentials, then either a different password was used on install or manually changed at a later time, or there is an issue with the SQL Server install itself. In either case, your best path forward would be to work with IT to determine what is causing the SQL Server to fail, and ultimately might require a reinstall of the SQL Server itself.

Thank you,  
Dan

---

## [Reply #7] Charlie (@Charlie)
*Posted: 2026-01-16T05:13:37.632Z*

Hi [@DanHartman\_Hamilton](/u/danhartman_hamilton) ,

Thank you for your reply.

I followed your instructions to perform the operation, and the response in the “Test Connection” of step 3 was “The connection has been successfully tested”. It seems that I have to turn to the IT support team. However, we do not have a dedicated IT staff at present, and I am currently in charge of these related matters.

Now I want to reinstall SQL Server, and I would like to know if I can achieve the goal of reinstalling the SQL Server database **without** reinstalling Venus? This SQL Server was installed together with Venus when Venus was first set up.

Thank you

---

## [Reply #8] DanHartman_Hamilton (@DanHartman_Hamilton)
*Posted: 2026-01-16T14:19:06.298Z*

Hi [@Charlie](/u/charlie),

Yes, it’s possible to reinstall the SQL Server without reinstalling VENUS, as it’s a standalone application provided by Microsoft. It can be uninstalled through Windows Apps by following the prompts after selecting Uninstall.

[![{00A97A57-8603-41EE-BD67-3BACF79F7254}](images/7112_001_e9c1b22275ac62e7f95902983090a25dfa10bc2c_2_690x97.png)

{00A97A57-8603-41EE-BD67-3BACF79F7254}965×136 23.5 KB](images/7112_001_e9c1b22275ac62e7f95902983090a25dfa10bc2c_2_690x97.png "{00A97A57-8603-41EE-BD67-3BACF79F7254}")

For installation, we have a guide to assist with this process, available at this [link](https://download.hamiltonsupport.com/wl/?id=2LV36k3nohIe2O24kvTho6rT6Arn2UKT). The installer can be found in the ‘redist’ subfolder of the VENUS 6 installer folder (this is outlined in the guide as well).

As you are only experiencing this issue on 2 out of 6 PCs, I suggest comparing Windows Update History across the PCs to see if there are any differences. There have been Windows Updates in the past which have directly affected SQL Servers and .NET Frameworks, both of which VENUS use. If you are able to identify updates on the two failing PCs that aren’t on the other four, or vice versa, then either post them here, or search their codes through Microsoft to determine any known issues and potential fixes (either a new update currently available or rolling back the offending update).

Thank you,  
Dan

---
