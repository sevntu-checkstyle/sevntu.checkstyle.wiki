0. Install maven3
3. Checkout checkstyle sources and build them.
```
hg clone http://checkstyle.hg.sourceforge.net:8000/hgroot/checkstyle/checkstyle
cd checkstyle
mvn install
mvn jar:test-jar install
```
generate Eclipse project file ".project" for checkstyle:
```
mvn eclipse:eclipse
```

1. Checkout eclipse-cs sources (https://sourceforge.net/projects/eclipse-cs/develop).
```
cvs -d:pserver:anonymous@eclipse-cs.cvs.sourceforge.net:/cvsroot/eclipse-cs login 
cvs -z3 -d:pserver:anonymous@eclipse-cs.cvs.sourceforge.net:/cvsroot/eclipse-cs co -r v5_3_0 .
```
2. Build 
```
cd net.sf.eclipsecs.checkstyle
mvn install
cd ../net.sf.eclipsecs.core
mvn install
cd ../net.sf.eclipsecs.ui
mvn install
```
3. Comment out all modules in file and install net.sf.eclipsecs.parent
```
cd ../net.sf.eclipsecs.parent
Comment out all modules in pom.xml
mvn install
```
4. Compile SevNTU sources:
```
cd checks-for-upstream
mvn install
cd ../eclipse-plugin-plugin
mvn install
```
5. That is all - now you are able to build Sevntu plugin for Eclipse checkstyle plugin
Import "as Maven projects" in Eclipse workspace following projects for convenient work
```
checkstyle
checkstyle-sevntu
eclipsecs-sevntu-plugin
```
6. To create Plugin jar select project "eclipsecs-sevntu-plugin", in context menu "Export -> Plug-in Deployment/Deployable plug-ins and fragments". Press "Next" . Provide Destination Directory. Press "Finish".

7. Result jar - com.github.sevntu.checks_1.0.0.jar. Should be copied to <ECLISE_FOLDER>/pligins. Launch Eclipse. Select menu - Window - Preferences -> Checkstyle. Select Configuration and press "Configure". In list of groups will be "SevNTU checks". Enjoy. 