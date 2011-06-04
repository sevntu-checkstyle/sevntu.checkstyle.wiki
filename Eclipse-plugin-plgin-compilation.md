0. Install maven3
3. Checkout checkstyle sources and build them.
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

4. Build test-jar for them with command "mvn jar:test-jar install"
5. That is all - now you are able to build Sevntu plugin for Eclipse checkstyle plugin