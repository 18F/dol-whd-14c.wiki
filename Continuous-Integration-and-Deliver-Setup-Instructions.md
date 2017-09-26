# Jenkins Server Setup
1. [Install and setup Jenkins on your build server](https://jenkins.io/download/).
2. Create a new "FreeStyle Project".
3. Install and enable the following plugins for your Jenkins instance: GitHub Branch Source Plugin, GitHub Integration Plugin and MSBuild Plugin.
   1. From your Jenkins Dashboard, click Manage Jenkins >> Manage Plugins
   2. Under the "Available" plugins tab, search for the plugins above and check the box next to the plugin you want to install.
   3. Click "Download now and install after restart" and wait for your Jenkins instance to restart
4. Install necessary tools on Jenkins server
   1. Connect to your Jenkins instance via a remote desktop connection
   2. [Download and install Visual Studio Build Tools](https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=BuildTools&rel=15) on your Jenkins build server. Be sure to select the Visual C++ build tools, Web development build tools, .NET Core build tools libraries during installation.
   3. [Download nuget.exe](https://www.nuget.org/downloads) on your build server.
   4. [Download and install webdeploy](https://www.microsoft.com/en-us/download/details.aspx?id=43717)
5. Configure your project to pull from GitHub
   1. Log back into your Jenkins dashboard and navigate to the configuration settings of the freestyle project you created in step 2.
   2. Select "Git" as the source control management system in the Source Code Management section
   3. Enter the url to your GitHub repository (.git) that you want to link to Jenkins
   4. Enter the branch that you want to link to this FreeStyle Project
   5. In the Build Triggers section, select "GitHub hook trigger for GITScm polling".
   6. In the Build Environment section, select "Delete workspace before build starts".
4. Configure your build steps
    1. Log back into your Jenkins server and navigate to your Dashboard. Click on Manage Jenkins >> Global Configuration Tool. Scroll down to the MSBuild section and click "Add MSBuild Step".
    2. Enter a name for your MSBuild Step.
    3. Enter the path to MSBuild.exe on your Jenkins server
       ```
       # Example
       C:\Program Files (x86)\Microsoft Visual Studio\2017\BuildTools\MSBuild\15.0\Bin
       ```
    4. Click "Save" at the bottom of the page
    5. Create a build step to restore nuget packages for your project. Do this by clicking the "Add build step" drop down and choosing "Windows Batch Command"
       ```
       <path to nuget.exe> restore <path to visual studio .sln file>

       # Example:
       C:\nuget.exe restore DOL.WHD.Section14c.sln
       ```
    5. Create build step to build your project solution. Do this by clicking the "Add build step" drop down and choosing the "Build a Visual Studio project or solution using MSBuild". Choose the name of your msbuild installation you designated earlier. Enter the following parameters below into the command line arguments section:

       ```
       /P:AllowUntrustedCertificate=true /p:DeployOnBuild=true /p:WebPublishMethod=Package /p:DeployIISAppPath="section14c-api" /p:PackageAsSingleFile=true /p:PackageLocation="C:\temp\web.zip"
       ```
      
     6. Create post build step to deploy your application to an azure vm

        ```
        #Example
        "C:\Program Files (x86)\IIS\Microsoft Web Deploy V3\msdeploy.exe" -verb:sync -source:package="C:\temp\web.zip" -dest:contentPath="Default Web Site",computerName="https://dol-whd-section14c-api-int.eastus.cloudapp.azure.com:8172/msdeploy.axd?site=Default%20Web%20Site",username="section14c",password="0H2h!1Y#b!q73WS",authType="Basic",includeAcls="False" -allowUntrusted
         ```
# Target Deploy Server

