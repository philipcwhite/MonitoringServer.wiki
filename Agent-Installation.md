#Installation

1. Download the Monitoring Agent from https://github.com/philipcwhite/MonitoringAgent/releases

2. Run the Installer

3. Start the service.  When it is started it will create an xml file called MonitoringAgent.xml.  This has all of the default settings.  If this is deleted, restarting the agent will recreate it.  If you manually edit it, the agent will not overwrite it.  By default the agent sends data to localhost.  You will want to change this setting to your Monitoring Server's hostname.

`<Agent>
  <Configuration Property="server" Value="localhost" />
  <Configuration Property="tcp_port" Value="10000" />
  <Configuration Property="ssl_enabled" Value="False" />
</Agent>`

4.  Restart the Agent to have it pick up the new settings.

