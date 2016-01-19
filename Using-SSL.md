This guide will help you enable SSL communications for the Monitoring Agent and Collector.  I have set SSL to run at TLS 1.2 by default.  The MSI installer includes a fake self-signed certificate that will work for communication.  If you require a high level of security, I recommend that you use your own certificate and turn on certificate validation in the code.  We may have configuration options for this later but as of now we essentially just accept all correctly formatted certificates.  SSL is all or nothing.  If it is enabled on the collector then it has to be enabled on all agents.  It does add security but it also slows down network traffic.

When the Agent and server are run for the first time they will create configuration files.  To override this with your own configuration file you can simply replace the configuration file with yours of the same name.  This way if you do a mass agent deployment, you just have to configure one xml file and copy it out to all of the servers running the agent.

The Agent will create a configuration file called MonitoringAgent.xml

`<Agent>`
  `<Configuration Property="server" Value="localhost" />`
  `<Configuration Property="tcp_port" Value="10000" />`
  `<Configuration Property="ssl_enabled" Value="False" />`
`</Agent>`

To enable SSL communications on the agent, change the configuration value for ssl_enabled from False to True.  Save the configuration and restart the agent.  

On the Monitoring Server the configuration file is currently called ServerConfiguration.xml.  In a future release this file will most likely be updated to reflect the Agent file.

`<server-config>`
  `<object class="server" parameter="server" value="localhost" />`
  `<object class="server" parameter="tcp_listen" value="10000" />`
  `<object class="server" parameter="ssl_enabled" value="false" />`
  `<object class="server" parameter="cert_pass" value="password" />`
`</server-config>`

For this file you need to change the configuration value for ssl_enabled from False to True as well.  Restart the MonitoringCollector service and SSL will be enabled on the Collector.

