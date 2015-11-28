Here is what you need to know to setup Eclipse for Runway SDK development

# 1) Download and configure Eclipse

As of this writing, the latest version of Eclipse to support a production version of AJDT, which is the AspectJ visual development toolkit, is Kepler. Since support for Java 6 is being abandoned for Runway, you will need to download the version of Kepler that supports Java 8.

Download: http://www.eclipse.org/downloads/packages/release/Kepler/SR2-WITH-JAVA8-PATCHES

Modify the eclipse.ini file and change the following properties:

`-Xms40m
-Xmx512m` 

to 

`-Xms256m
-Xmx1536m` 

**Mac OSX**

Locate the eclipse.ini file by right clicking on the "eclipse.app" file and select "Show Package Contents". Navigate to "Contents->MacOS->eclipse.ini".
