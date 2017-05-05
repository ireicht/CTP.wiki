Welcome to the CTP (unofficial) dev-environment setup wiki!

Here are just some notes while I tried getting CTP ready for development

Relatively straight forward with some minor tricks you should know ;-). Tested on:

- Windows10
- JDK8.xxx
- Apache Ant1.9.7
- Eclipse Neon

Install notes:

Installing Apache ANT (https://wiki.apache.org/ant/AntOnWindows)
if manual install, make sure that uservariable (environment variables) ANT_HOME (path\to\ant) and JAVA_HOME (path\to\java\jdk) are set.
Add path to the bin directory of ant (C:\path\to\ant\bin) to the PATH environment variable.

- Checkout CTP source code from github https://github.com/johnperry/CTP
- I would recommend extending your features based on the latest release (e.g. git checkout x67)
- In Eclipse klick on File -> Import -> (to your previously checked out CTPsrc)
- (be aware, error appear but can be fixed easily) When Eclipse asks, use Project-Wizzard -> Java (Create a Java Project from an Ant Buildfile)

In Eclipse errors appear, therefore modify Buildpath. Select "Add external JARs" to Buildpath:
- sunjce_provider.jar (/path/to/java/jdk/lib/ext)
- jce.ar (/path/to/java/jdk/lib)

Now you can program CTP as you wish using Eclipse 👍 

If you want to build an CTP installer:

open cmd
navigate to CTP root (where file build.xml is located)
type "ant" and hit enter
BUILD SUCCESSFUL should be printed
"If you want to lauch CTP using "Launcher.jar" then copy the file "example-config.xml" into the directory where Launcher.jar is located and rename it to config.xml.