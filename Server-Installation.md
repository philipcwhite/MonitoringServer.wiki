# Installation

1.  Download the Monitoring Server https://github.com/philipcwhite/MonitoringServer/releases

2. Install SQL Server (Express is fine).  

3. In SQL Server create a login for "NT AUTHORITY\NETWORK SERVICE" and set it's server role to sysadmin.  It will not need sysadmin privileges but this will make setup easier.  

4. Copy the Monitoring folder to C:\inetpub\wwwroot.  Set this up as an ASP.Net Application and make sure it's App Pool is running as Network Service.  To do this, open IIS Manager, expand localhost and then sites.  Right click on Monitoring and select "Convert to Application"

5. Install the services by running the installers included in the release: MonitoringCollectorWS, MonitoringDataEngineWS, MonitoringEventEngineWS.

6. The Collector needs access to read and write to the installation folder.  You must grant the "Network Service" account write access this folder.  

7. If your firewall is enabled, you need allow the collector access to the network.

8. On first load of the webpage, the database will be created along with the user account "admin", password "password".  You can log in and change or remove this account.  

9. Start the Monitoring Services in any order.


