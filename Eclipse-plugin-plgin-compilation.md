0. Install maven3
1. Checkout eclipse-cs sources.
2. Build eclipse-cs-parent. It may be fail at compilation. Remove from aggregate pom.xml unbuildable projects.
3. Checkout checkstyle sources.
4. Build test-jar for them with command "mvn jar:test-jar install"
5. That is all - now you are able to build Sevntu plugin for Eclipse checkstyle plugin