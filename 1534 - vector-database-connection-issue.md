# Vector Database connection issue

- **Topic URL:** https://labautomation.io/t/vector-database-connection-issue/1534
- **Topic ID:** 1534
- **Total Posts:** 5

---

## [Question #1] Gareth Price (@Gareth)
*Posted: 2023-05-18T13:28:35.638Z*

Does anyone else ever get problems with methods failing to start at the following step?

[![image](images/1534_001_42bb107f7ef4d83ddfc086594defdad9584b6369.png)

image1351×64 5.33 KB](images/1534_001_42bb107f7ef4d83ddfc086594defdad9584b6369.png "image")

  

[![image](images/1534_002_cb02b7a76ba9d076b1556691d5c3eda7e288a47d.png)

image619×538 20.9 KB](images/1534_002_cb02b7a76ba9d076b1556691d5c3eda7e288a47d.png "image")

I’ve tried restarting, all the usual stuff, but sporadically get this… weird!

---

## [Reply #2] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-05-18T14:34:04.277Z*

[@Gareth](/u/gareth) - Can you please share the entire contents of the run trace file?

Thanks.

-Nick

---

## [Reply #3] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-05-18T14:43:30.754Z*

The first thing I would try would be re-preparing the Vector database server. Sometimes this will clear SQL server related issues on installations that have been active for some time.

[![image](images/1534_001_528573b777419abce37d09a697f02995599c6d9e_2_690x318.png)

image1902×878 312 KB](images/1534_001_528573b777419abce37d09a697f02995599c6d9e_2_690x318.png "image")

If you are using an administrator level account, you should be able to use a trusted connection.

Hopefully this resolves it.

-Nick

---

## [Reply #4] Gareth Price (@Gareth)
*Posted: 2023-05-19T12:27:32.524Z*

Thanks Nick! I didn’t know about the Prepare Server button - I’ll try that next time I have problems. If that doesn’t work I’ll put the full logs here.

Just for info, what’s the normal password that’s used for the login settings in your screenshot? The box above the Prepare server button…

---

## [Reply #5] Nick Healy (@NickHealy_Hamilton)
*Posted: 2023-05-19T14:24:18.844Z*

Hi Gareth,

Check page 40 of the [VENUS programmer’s manual](https://download.hamiltonsupport.com/wl/?id=VQY0XAzTfcT7KY29A1YJtZVFwZ7GMOO2&path=Hamilton%20Guides%2FVENUS%20four%20Programmers%20Manual.pdf&mode=grid), it contains the default HAMILTON SQL user account login credentials that install with VENUS (used when run control needs to connect to the Vector database at the onset of runs for SQL server authentication).

When VENUS installs SQL server and creates the Vector database instance, it sets up a default (Hamilton) SQL user account to be used for database connections. This account is automatically set up with permissions and server roles that allow for robust connection to SQL server, regardless of the user permissions for whoever is logged into Windows. By default, the login settings will be set to not use a trusted connection, and to use this account when connecting to the database.

If it is set for ‘trusted connection’ then the credentials of the current user will be used. If the user does not have appropriate permissions, this can lead to connection failures and other issues.

Using SQL server management studio, you can reset the password for the Hamilton account if it is desired to not use the default password. Sometimes there are local IT policies that enforce password rules that the default doesn’t meet, but this is rather uncommon.

-Nick

---
