##1. Overview
Topcoder has a Web Arena for Single Round Match contests. This is client-side of the application. This is an independent Single Page Application built on AngularJS with bootstrap responsive UI which communicates with the Java backend over HTTP using socket.io and other APIs.

##2. Application Structure
The application follows directory structure provided below: 
* **app** – contains the source code of application
* **config** – contains the configuration file for linux and windows
* **new_relic** – contains files required for integration with new relic server monitor 
* **thirdparty** – contains thirdparty plugins used in the applications
* **Gruntfile.js** –  the Grunt configuration file 
* **package.json** – the nodejs configuration file
* **bower.json** – the bower configuration file
* **Procfile, heroku.js** – configuration related to Heroku platform
* **.git*** files – files related to git required to checkout dependency sources  

##3. Configuration##
Even though this is a client-side app, most of the properties of this application are configurable. As we still try to follow 12factor, the configuration variables are expected to be set as environment variables. Values of the properties are present in the scripts inside config folder, and will be substituted into the app/js/config.js file on build.

For this reason before running build, we need to execute the linux or windows script inside config folder based on the platform to set the environment variables.

## 4. Environment

* NodeJS
* Grunt
* Bower
* AngularJS
* Git

## 5. Code Repository

https://github.com/appirio-tech/arena-web

Make sure you ask for access to this repository in the discussion forum of your project.

##6. VM Environment

Upon registration as a submitter or reviewer you will need to request an Arena VM in order to make Web Arena functioning properly. To request your image, please post in contest forum.

Before requesting your VM, you need to ensure that you have an SSH key created and in your member profile. Instructions to do so are here: 

http://www.topcoder.com/wiki/display/projects/Generate+SSH+Key,

And instructions to connect afterwards are here: 

http://www.topcoder.com/wiki/display/projects/Connect+Using+SSH+Key.

Once you get your VM IP, you need to add the following line in your hosts file as shown in section 7.13

    <<vm-ip>>	tc.cloud.topcoder.com

## 7. Deployment Instructions

1. Go to http://nodejs.org/download and download Mac OS X Installer (.pkg) #Universal .
[[setup/mac/NodeInstallerDownload.PNG|setup guide]]

2. Click the downloaded installer and install NodeJS on your system.
[[setup/mac/InstallNode-1.PNG|setup guide]]
[[setup/mac/InstallNode-2.PNG|setup guide]]
[[setup/mac/InstallNode-3.PNG|setup guide]]
[[setup/mac/InstallNode-4.PNG|setup guide]]
[[setup/mac/InstallNode-5.PNG|setup guide]]

3. Once the installation is done, open the command prompt and run following commands to verify the successful installation as shown below:<br/>

   a. **node –v**<br/>
   b. **npm –v**<br/>
  These commands should display version of the installed node and npm
[[setup/mac/NodeInstallationVerify.PNG|setup guide]]

4. Next check if git is already installed or not (where in few Mac OS X versions, it comes by default)

  a. Verify the installation by typing git in the Terminal as below (if it is not installed or not in the path it will print command not found):
[[setup/mac/GitInstallationVerify.PNG|setup guide]]

  b. So, If git is not installed by default with your OS X Version, just go to http://git-scm.com/download/mac and  download Git installer. 
[[setup/mac/GitDownload.PNG|setup guide]]

     If download didn’t start automatically, click “**click here to download manually**”. 
     You’ll be navigated to http://sourceforge.net/projects/git-osx-installer/files/ choose required version as per your choice and download **.dmg** file
[[setup/mac/GitDownloadInstallerSF.PNG|setup guide]]

     Upon clicking downloaded installer, you’ll see it getting mounted and opened up with the contents in it.
  [[setup/mac/GitInstaller-1.PNG|setup guide]]

     Click .pkg file shown in it. If you see an error like this.
[[setup/mac/GitAppRunError.PNG|setup guide]]

     Just do a right click on .pkg again, now click “Open” in that menu, you’ll see this window now.
[[setup/mac/GitAppRun.PNG|setup guide]]

  Now just click “Open” and continue through steps.
[[setup/mac/GitInstaller-2.PNG|setup guide]]
[[setup/mac/GitInstaller-3.PNG|setup guide]]
[[setup/mac/GitInstaller-4.PNG|setup guide]]

  After finishing the setup, verify the installation by typing git in the Terminal as below (if it is not  installed or not in the path it will print command not found): 
[[setup/mac/GitInstallationVerify.PNG|setup guide]]

5. Go to a directory of choice where you want to check out the code from Github and run following command to clone the arena-web:
    **git clone https://github.com/appirio-tech/arena-web**
[[setup/mac/GitClone-2.PNG|setup guide]]

6. Now you can go to the folder where you cloned the repository in step 5 & you should be able to see the source code in the arena-web folder.

7. Next, install bower globally by running following command in the command prompt:

   **npm install bower –g** (add sudo if it prompts an error)
    Once bower is successfully installed you should be able to see screen something as below without any errors:
[[setup/mac/BowerInstall.PNG|setup guide]]

8. Now install grunt-cli in the same way using following command:

    **npm install grunt-cli –g** (or npm install grunt-cli -g both are same) 

    When grunt-cli is successfully installed you should be able to see screen something as below without any  errors:
[[setup/mac/GruntCliInstall.PNG|setup guide]]

9. Now to install all the dependencies, again go inside arena-web folder and run following command in the root directory where package.json is present:

   **npm install**
[[setup/mac/npmInstall.PNG|setup guide]]

   If you are using bower for first time it may ask some additional parameters like report anonymous usage, press y or n based on your preference.
   Once everything is successfully installed, you should be able to see a screen as below without any errors:
[[setup/mac/npmInstall-Verify.PNG|setup guide]]

10. Now, open the Terminal  and navigate to config folder inside arena-web. Run following command to set all configuration properties as the environment variables:

    **. ./dev-local.sh** (or source dev-local.sh)
    [[setup/mac/LocalVarsSet.PNG|setup guide]]
**   (if you see any permission error in executing it, give proper permissions to it and run again)**
   _You can verify if variables are set, by simply printing any variable stated in script as above._

11. Once above command succeeded, go to parent directory arena-web and run grunt in the same window. This will build the application. 
[[setup/mac/GruntRun.PNG|setup guide]]

	This will perform the following tasks:
	a. Clean the build directory.
	b. Populate **config.js** with the environment variables.
	c. Package all the JS code into a single file using Browserify and put it in build/js/bundle.js.
	d. Package and minify all css code into a single file using the cssmin grunt plugin, and put it in build/css/bundle.css.
	e. Copy all html and image file over to build.

    Also you we see a new build folder in arena-web directory if you are running it first time.
[[setup/mac/BuildFolder.PNG|setup guide]]

	Also, if you want to release the app run:									
	**grunt release**<br/>
	Release is similar to build, but it works out of the build directory and minifies all the javascript. It copies everything to release.
[[setup/mac/GruntReleaseRun.PNG|setup guide]]

	Also, you can jslint to validate the js files. For this purpose execute following command inside web-arena folder:<br/>
	**grunt jslint**<br/>
[[setup/mac/GruntJSLintRun.PNG|setup guide]]

	This will validate all js files by grunt-contrib-jshint.

12. Now edit the **/etc/hosts** file to map loopback IP 127.0.0.1 to **arena.cloud.topcoder.com**. Also map IP address of the Topcoder VM you asked in section 6 to **tc.cloud.topcoder.com**. Make sure your editor has administrator permissions, if not run it as administrator.
        Here I’ve used ‘sudo nano /etc/hosts’
[[setup/mac/hostsFileModify.PNG|setup guide]]

##8. Run the application
http-server, a simple static webserver, is one of the dev dependencies. To serve the app from the build directory on port 3000, simply run following command in arena-web folder:

**npm start**
[[setup/mac/NPMStart.PNG|setup guide]]

Open your browser and go to http://arena.cloud.topcoder.com:3000 to access the application.