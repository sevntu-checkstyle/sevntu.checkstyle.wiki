1. Check java version
`java --version`
2. Install maven
`sudo apt-get install maven`
or download it from [[http://maven.apache.org]] unpack and add variables:
`export M2_HOME=path_to_maven
export PATH=$PATH:$M2_HOME/bin`
3. Install Mercurial. If you are using ubuntu 10.04, you need a new version from ppa:
[[https://launchpad.net/~mercurial-ppa/+archive/releases]]
4. Download Eclipse.
5. Install maven plugin from update site
[[http://m2eclipse.sonatype.org/sites/m2e]]
6. Install mercurial plugin from update site
[[http://www.javaforge.com/project/HGE#download]]
This update site is working only if you are registered and logged in to this site [[http://www.javaforge.com]].
7. Open Mercurial repositories view. Right click in it and add "hg:http://checkstyle.hg.sourceforge.net:8000/hgroot/checkstyle/checkstyle". Checkout it.
8. Right click on the project and choose "Maven/Enable dependency management"
9. Open "Preferences/Java/Installed JREs". Edit the used one and add to the default JVM arguments
`-Dtestinputs.dir=PATH_TO_CHECKSTYLE_PROJECT/src/testinputs/com/puppycrawl/tools/checkstyle -Dtestsrcs.dir=PATH_TO_CHECKSTYLE_PROJECT/src/tests/com/puppycrawl/tools/checkstyle`

Alternatively right click on the checkstyle project, choose "Run as/Run configurations". Double-click on the Junit to create new run configuration. In tab "test" choose Junit4 runner. In tab "Arguments" add to the VM arguments 
`-Dtestinputs.dir=PATH_TO_CHECKSTYLE_PROJECT/src/testinputs/com/puppycrawl/tools/checkstyle -Dtestsrcs.dir=PATH_TO_CHECKSTYLE_PROJECT/src/tests/com/puppycrawl/tools/checkstyle`