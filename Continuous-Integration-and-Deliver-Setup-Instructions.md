# Jenkins server configuration
1. [Install and setup Jenkins on your build server](https://jenkins.io/download/).
3. When you first login to your jenkins server, you will be asked to create a project if do not already have an existing one. Choose "Freestyle Project".
2. Install and enable AT LEAST the following plugins for your Jenkins instance: GitHub Branch Source Plugin, GitHub Integration Plugin, MSBuild Plugin, MSTest Plugin, and NodeJS Plugin.
   1. From your Jenkins Dashboard, click Manage Jenkins >> Manage Plugins
   2. Under the "Available" plugins tab, search for the plugins above and check the box next to the plugin you want to install.
   3. Click "Download now and install after restart" and wait for your Jenkins instance to restart
3. Install necessary tools on Jenkins server
   1. Connect to your Jenkins instance via a remote desktop connection
   2. [Download and install Visual Studio Build Tools](https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=BuildTools&rel=15) on your Jenkins build server. Be sure to select the Visual C++ build tools, Web development build tools, .NET Core build tools libraries during installation.
   3. [Download nuget.exe](https://www.nuget.org/downloads) on your build server
   4. [Download and install webdeploy](https://www.microsoft.com/en-us/download/details.aspx?id=43717)
4. Configure your build tools by setting the locations for MSBuild and NodeJS
    1. Log back into your Jenkins server and navigate to your Dashboard. Click on Manage Jenkins >> Global Configuration Tool. Scroll down to the MSBuild section and click "MS Build Installations".
    2. Enter a name for your MSBuild installation.
    3. Enter the path to MSBuild.exe on your Jenkins server
       ```
       # Example
       C:\Program Files (x86)\Microsoft Visual Studio\2017\BuildTools\MSBuild\15.0\Bin
       ```
    4. In the NodeJS section, click "NodeJS Installations"
    5. Enter a name for your NodeJS installation and check "Install Automatically"
    6. Choose a node version
    7. Finish configuring your build tools by clicking "Save" at the bottom of the screen
5. From your dashboard, click New Item and then select "FreeStyle Project". If you created a freestyle project in the second step, navigate to the freestyle project that you created by clicking on it in the dashboard.
6. Configure your project to pull from GitHub
   2. Select "Git" as the source control management system in the Source Code Management section
   3. Enter the url to your GitHub repository (.git) that you want to link to Jenkins
   4. Enter the branch that you want to link to this FreeStyle Project
   5. In the Build Triggers section, select "GitHub hook trigger for GITScm polling".
   6. In the Build Environment section, select "Delete workspace before build starts".
7. Create a build step to restore nuget packages for your project. Do this by clicking the "Add build step" drop down and choosing "Windows Batch Command"
       ```
       <path to nuget.exe> restore <path to visual studio .sln file>

       # Example:
       C:\nuget.exe restore DOL.WHD.Section14c.sln
       ```
    5. Create build step to build your project solution. Do this by clicking the "Add build step" drop down and choosing the "Build a Visual Studio project or solution using MSBuild". Choose the name of your msbuild installation you designated earlier. Enter the following parameters below into the command line arguments section:

       ```
       /P:AllowUntrustedCertificate=true /p:DeployOnBuild=true /p:WebPublishMethod=Package /p:DeployIISAppPath="<" /p:PackageAsSingleFile=true /p:PackageLocation="C:\temp\web.zip"
       ```
      
     6. Create post build step to deploy your application to an azure vm

        ```
        #Example
        "C:\Program Files (x86)\IIS\Microsoft Web Deploy V3\msdeploy.exe" -verb:sync -source:package="C:\temp\web.zip" -dest:contentPath="Default Web Site",computerName="https://dol-whd-section14c-api-int.eastus.cloudapp.azure.com:8172/msdeploy.axd?site=Default%20Web%20Site",username="section14c",password="0H2h!1Y#b!q73WS",authType="Basic",includeAcls="False" -allowUntrusted
         ```
# Target deploy server (api, ui, db)
  **NOTE: You must enable incoming traffic for ports 443(https), 80(http), 8172 (Web Deploy), and 3389 (RDP)**
  1. Add the IIS Role to the target deploy server; adding Internet Information Services (IIS) and various connected components to a server turns it into a Web Server. This needs to be done in order to run web applications on the server. 
     1. Connect to your target deploy server through a remote desktop connection
     2. Server Manager will open when you log in, click on "Add roles and features" near the top
     3. Click "Next"
     4. Make sure "Role-based" or "feature-based" installation is selected and click Next
     5. Make sure "Select a server from the server pool" is selected and click Next
     6. Select "Web Server (IIS)" from the list of Roles
     7. Click "Add features" from the new window
     8. Click "Next" on the next 4 screens, then click Install
     9. Wait until installation is complete, then click Close
  2. Install Web Deploy on the target deploy server
     1. Disable IE Enhanced Security Configuration by clicking on "Local Server" in the Server Manager, then click "On" next to the setting and change the setting to off for administrators
     2. Open the charms on the right side of the screen and select search, then type in Internet Information Services, click on the result in the list (this will open Internet Information Services (IIS) Manager
     3. Click on the triangle to the left of the VM listed in the Connections Menu
     4. When the popup asks if you would like to stay connected with the latest Web Platform components, click Yes. This will open the site to install the Web Platform Installer. Click on the Free Download button and run the installer.
     5. In the search bar for the Web Platform Installer type "Web Deploy"
     6. Click "Add" for all three of the Web Deploy 3.5 components, click install, and accept the terms of use, then wait for the install to complete
     7. Reboot the VM

