Here is what you need to know to setup Eclipse for Runway SDK development

# Download and configure Eclipse

As of this writing, the latest version of Eclipse to support AJDT, which is the AspectJ visual development toolkit, is Luna. Since support for Java 6 is being abandoned for Runway, you will need to download the version of Kepler that supports Java 8.

Download: http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/lunasr2

Modify the eclipse.ini file and change the following properties:

`-Xms40m
-Xmx512m` 

to 

`-Xms256m
-Xmx1536m` 

### Mac OSX

Locate the eclipse.ini file by right clicking on the "eclipse.app" file and select "Show Package Contents". Navigate to "Contents->MacOS->eclipse.ini".

# Download Plugins

### AJDT
AJDT is the Eclipse plugin for AspectJ. It does a number of useful things, including showing where advice is being woven into code. It allows you to navigate aspect code much like classes.

As of this writing, only a development version of AJDT for Luna has been released.

In Eclipse, go to 
    Help -> Install New Software

Enter the site URL: http://download.eclipse.org/tools/ajdt/44/dev/update

Select the following to install:
* AspectJ Development Tools
* Other AJDT Tools

### EGit
EGit should be included with Eclipse Luna

### Maven Integration for Eclipse - m2e (aka m2eclipse)
m2e should be included with Eclipse Luna

### Maven Integration for Eclipse - WTP (AKA m2e-wtp)
m2e-wtp should be included with Eclipse Luna

### Maven Integration for AJDT 
    Help -> Install New Software

Enter the site URL: http://dist.springsource.org/release/AJDT/configurator/

### M2E connector, buildhelper

Mac OSX

    Eclipse -> Preferences ->

Windows
    
    Window -> Preferences -> 

and then

    Maven -> Discovery -> Open Catalog. Search for buildhelper (by Sonatype)

# Download and Configure Runway SDK

In Eclipse:

    File -> Import -> Git -> Projects From Git -> URI

Set the URI to:

    git@github.com:terraframe/Runway-SDK.git

Click "Next". Follow the wizard, and when asked to select projects to import select the following (at a minimum):

* runwaysdk-main
* runwaysdk-common
* runwaysdk-client
* runwaysdk-server
* runwaysdk-test