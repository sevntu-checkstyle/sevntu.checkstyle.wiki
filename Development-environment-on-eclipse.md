Assuming that you have all written in [[Prepare Development Environment in Ubuntu 10.04]].
1. Install maven plugin from update site
[[http://m2eclipse.sonatype.org/sites/m2e]]
2. Install mercurial plugin from update site
[[http://www.javaforge.com/project/HGE#download]]
This update site is working only if you are registered and logged in to this site [[http://www.javaforge.com]].
3. Open Mercurial repositories view. Right click in it and add "http://checkstyle.hg.sourceforge.net:8000/hgroot/checkstyle/checkstyle". Checkout it.
4. Right click on the project and choose "Maven/Enable dependency management"
5. Open "Preferences/Java/Installed JREs". Edit the used one and add to the default JVM arguments
```
-Dtestinputs.dir=<PATH_TO_CHECKSTYLE_PROJECT>/src/testinputs/com/puppycrawl/tools/checkstyle 
-Dtestsrcs.dir=<PATH_TO_CHECKSTYLE_PROJECT>/src/tests/com/puppycrawl/tools/checkstyle
```
Alternatively right click on the checkstyle project, choose "Run as/Run configurations". Double-click on the Junit to create new run configuration. In tab "test" choose Junit4 runner. In tab "Arguments" add to the VM arguments.