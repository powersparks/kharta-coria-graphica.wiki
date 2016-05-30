# Welcome to the KCG Wiki!
What is the best way to figure out to use or contribute to the KCG project? To get started, you need to have The Basics, which installs and configures the TC Platform 9.x.
## The Basics
1. Get [Telligent Community](https://community.telligent.com/)
1. Install the web site, configure, and learn how to [develop](https://community.telligent.com/developers/) community
1. Using Visual Studio 2015, get this [GitHub](https://github.com/powersparks/kharta-coria-graphica) project, and update your references to Community libraries, update Server references to your own server, in the "app.config" and build the solution.
1. Turn off the IIS web site then copy the project's "bin/debug/*.dll" to the Telligent Community web site.
1. Add the "app.config" connection string to the "connectionStrings.config" file
1. Copy the project's "bin/debug/*.dll" and connectionStrings.config to the JobService (created as part of your setup of the site)
1. Create the Sql Server Database, call it "Kharta"
1. Start your server web site, Enable the Kharta Extension
1. Your ready to start using or modifying the Kharta Solution.

This project is a [Telligent](https://www.telligent.com/) Community plugin, and you can learn about the TC Platform 9.0 Content Model [here:](https://community.telligent.com/training/w/developer90/52421/defaultwikipage)

![Content Model](https://community.telligent.com/cfs-file/__key/communityserver-wikis-components-files/00-00-00-07-14/Content-Model.png)

## Using The KCG Extensions
