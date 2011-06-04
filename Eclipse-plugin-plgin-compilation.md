0. Install maven3
1. Checkout eclipse-cs sources (https://sourceforge.net/projects/eclipse-cs/develop).
```
cvs -d:pserver:anonymous@eclipse-cs.cvs.sourceforge.net:/cvsroot/eclipse-cs login 
cvs -z3 -d:pserver:anonymous@eclipse-cs.cvs.sourceforge.net:/cvsroot/eclipse-cs co -r v5_3_0 .
```
2. Build eclipse-cs-parent. It may be fail at compilation. Remove from aggregate pom.xml unbuildable projects.
```
cd net.sf.eclipsecs.parent/pom.xml
mvn install
```
comment module "<module>../net.sf.eclipsecs-updatesite</module> "
3. Checkout checkstyle sources.
4. Build test-jar for them with command "mvn jar:test-jar install"
5. That is all - now you are able to build Sevntu plugin for Eclipse checkstyle plugin