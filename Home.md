###Welcome to the Monitoring Server wiki!

The Monitoring Server aims to be a fully functional monitoring tool for Windows and possibly more at some point in the future.  It is written in VB.Net and it utilizes SQL Server as it backend.  Unlike most Windows monitoring solutions that use WMI over the wire, I've chosen to write a small agent and have it send data back over port 10000 using TCP and encrypted packets.  This is a one way data flow (agent to server) with no user authentication.  

The application is currently in development and I update it quite frequently so please make sure you are using the latest build as code changes could break functionality.  

You might wonder why anyone would do this when there are several other monitoring tools on the market?  Why not use Nagios?  I've been working with monitoring solutions for almost a decade and have tried or used a good majority of these products.  I always run into situations where these products can't do something or the learning curve is too steep (custom programming languages with no documentation).  I'm aiming to make a simple open source solution that is approachable and since it's written in VB.Net and runs on SQL Server, it should be easier for end users to customize it to their needs.
