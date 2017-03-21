# 1. Allow non windows user
 1. Start SQL Server Management Studio (SSMS)
 1. In SSMS, right click on the server name and go to properties.
 1. Go to the "Security" item on the left.
 1. There are 2 radio buttons at the top: Windows Authentication Mode and SQL Server and Windows Authentication mode. You want to check the 2nd button.

# 2. Add a sql user
1. In SSMS, on the left, go to server name > Security > Logins > Right Click > New Login > SQL Server Auth
1. Enter the default database = <database name>
1. Check the server Roles = public and sysadmin
1. Check the user mapping = <database name>, db_datareader and public

# 3. Allow remote connection for SQL Server Express
1. Log into your server through Remote Desktop Connection (instructions for connecting to your server through RDC can be found here).
1. Click Start, Programs, Microsoft SQL Server 2005/2008/2012 and select SQL Server Configuration Manager.
1. Select SQL Server Network Configuration
1. Double click on Protocols for SQLEXPRESS
1. Right click TCP/IP and select Properties
1. Scroll down to IPAll make sure TCP Dynamic Ports is blank and that TCP Port is set to 1433.
1. Click OK
1. Make sure that port: 1433 is enable on your VDS firewall (instructions for enabling firewall ports can be found here).
1. Mixed mode authentication must also be enabled for remote connections (instructions for enabling firewall ports can be found here). 
1. Make sure that the SQL Browser is enabled and running.  

see http://support.webecs.com/kb/a868/how-do-i-configure-sql-server-express-to-allow-remote-tcp-ip-connections-on-port-1433.aspx

# 4. Allow the port in Windows Firewall
1. Open Windows Firewall by clicking the Start button Picture of the Start button, and then clicking Control Panel. In the search box, type firewall, and then click Windows Firewall.
1. In the left pane, click Advanced settings.  Administrator permission required If you're prompted for an administrator password or confirmation, type the password or provide confirmation.
1. In the Windows Firewall with Advanced Security dialog box, in the left pane, click Inbound Rules, and then, in the right pane, click New Rule.
1. Follow the instructions in the New Inbound Rule wizard.

see https://social.technet.microsoft.com/Forums/office/en-US/982a0db5-9afa-4f97-8e11-a860cd66177c/how-do-i-configure-firewall-rule-to-open-a-specific-port?forum=w7itprosecurity