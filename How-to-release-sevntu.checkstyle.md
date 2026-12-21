# Sevntu Release Process

## Prerequisites

* Install the necessary software
  * Java
  * Maven
  * `sudo apt install git`
  * `sudo apt install xmlstarlet`
  * `sudo apt install jq`
* Set up your user name and email in Git.
  * `git config user.email`
  * `git config user.name`
* [Follow Sonatype setup](http://central.sonatype.org/pages/ossrh-guide.html), this includes :
  * Setup JIRA account, [link](https://issues.sonatype.org/secure/Signup!default.jspa),
    and request write access to repository
    ([example](https://issues.sonatype.org/browse/OSSRH-11819)).
  * Create a GPG key set and upload
    ([example](https://github.com/sevntu-checkstyle/dsm-maven-plugin/wiki/How-to-config-GPG-and-sign-artifact-with-it))
  * Setup ~/.m2/settings.xml to include the servers
    ([instructions](http://central.sonatype.org/pages/apache-maven.html)).
    Follow Maven guide on how to encrypt passwords
* verify that all CI are green, all CI badges should be green -
  [https://github.com/sevntu-checkstyle/sevntu.checkstyle](https://github.com/sevntu-checkstyle/sevntu.checkstyle)
* Identify next version of Sevntu.

## Manual Release Activities

0)
Prep contribution.
(TODO number)

0.1)
Clone contribution using SSSH and enter it.

```
git clone git@github.com:checkstyle/contribution.git
cd contribution
```

0.2)
Reset it.

```
git reset --hard HEAD
git clean -f -d
git checkout master
git fetch origin
git reset --hard origin/master
```

0.3)
Package releasenotes-builder.

```
cd releasenotes-builder
mvn package
cd ../..
```

**Note:** Ensure there are no errors.

1)
Prep sevntu.

1.1)
Clone Sevntu using SSH and enter it.

```
git clone git@github.com:sevntu-checkstyle/sevntu.checkstyle.git
cd sevntu.checkstyle
```

1.2)
Reset it.

```
git reset --hard HEAD
git clean -f -d
git checkout master
git fetch origin
git reset --hard origin/master
```

2)
Identify, clone and compile the necessary version of Eclipse-CS plugin
(taken from [SevNTU plugin for EclipseCS plugin compilation](https://github.com/sevntu-checkstyle/sevntu.checkstyle/wiki/SevNTU-plugin-for-EclipseCS-plugin-compilation))

2.1 Pick the eclipse-cs tag matching this repo
```
cd sevntu-checks
ECLIPSECS_TAG_NAME=$(grep "eclipsecs.version" ../eclipsecs-sevntu-plugin/pom.xml \
  | head -n 1 | sed -E "s/<(\w|\.|\/)*>//g" | tr -d '[:space:]' | sed "s/-SNAPSHOT//")
echo "eclipse-cs tag: $ECLIPSECS_TAG_NAME"
cd ..
```

2.2 Checkout latest tagged eclipse-cs "sources":
``` 
rm -rf .ci-temp/eclipse-cs
git clone --branch "$ECLIPSECS_TAG_NAME" --single-branch --depth 2 \
  git@github.com:checkstyle/eclipse-cs.git .ci-temp/eclipse-cs
```


2.3 Build eclipse-cs
```
(cd .ci-temp/eclipse-cs && mvn install -Dcheckstyle.skip=true)
export ECLIPSECS_P2_REPO_URL="file:$(pwd)/.ci-temp/eclipse-cs/net.sf.eclipsecs-updatesite/target/repository"
```

2.4 Compile SevNTU sources:
```
cd sevntu-checks
mvn install
cd ../
mvn clean install -f eclipse-pom.xml -Declipsecs.p2repo.url="$ECLIPSECS_P2_REPO_URL"
```

Ensure there is no Errors!!!


3)
Start updating all versions in Sevntu.

3.1)
Setup version variables.

```
OLD_VERSION=$(git describe --abbrev=0)
echo $OLD_VERSION
NEW_VERSION=1.21.0
```

**Note**: The value for `NEW_VERSION` should be swapped with the actual new release value.

3.2)
Update version in all files.

```
./pom-version-bump.sh $OLD_VERSION $NEW_VERSION
```

**Note**:
Expected to update - 9 files:

```
eclipse-pom.xml
eclipsecs-sevntu-plugin-feature/feature.xml
eclipsecs-sevntu-plugin-feature/pom.xml
eclipsecs-sevntu-plugin/META-INF/MANIFEST.MF
eclipsecs-sevntu-plugin/pom.xml
sevntu-checks/pom.xml
sevntu-checkstyle-idea-extension/pom.xml
sevntu-checkstyle-sonar-plugin/pom.xml
update-site/pom.xml 
```

3.3)
Manually update `README.textile` with the new Compatibility Matrix.

4)
Deploy all projects.

```
./deploy-all.sh
```

**Note:** Make sure that there are no "[ERROR]" in logs and everything completes successfully.

**Note:** This process will create artifacts for later deployment in another directory.

5)
Start Uploading to Maven Central.

Make sure you have `~/.m2/settings.xml`
```
$ cat ~/.m2/settings.xml 
<settings>
  <servers>
    <server>
      <id>central</id>
      <username>B...H</username>
      <password>eF.....O6</password>
    </server>
  </servers>
</settings>
```

5.1)
Deploy.

```
./deploy.sh --maven-central
```

5.2)
To finish publishing visit https://central.sonatype.com/publishing/deployments 
with creds for "sevntu_xxxxx"
Few few minutes 3 artifacts from "Publishing"(blue) should be "Published"(green).
Arifacts at https://repo1.maven.org/maven2/com/github/sevntu-checkstyle/sevntu-checks/ shows up far later. 

6)
Complete release process in Git.

6.1)
Do version bump to Git.

```
git add .
git commit -m "config: version bump to $NEW_VERSION"
git push origin
```

6.2)
Do tagging for [master branch](https://github.com/sevntu-checkstyle/sevntu.checkstyle/releases): 

```
git tag -a $NEW_VERSION -m 'release $NEW_VERSION'
git push --tags
```

6.3)
Swap to the directory which contains all artifacts created by `deploy-all.sh`.

 
```
cd /tmp/sevntu.checkstyle.gh/sevntu.checkstyle
```

6.4)
Change config protocol to SSH.

```
sed -i 's/url = https:\/\/github.com\/sevntu-checkstyle\/sevntu.checkstyle.git/url = git@github.com:sevntu-checkstyle\/sevntu.checkstyle.git/g' .git/config
```

6.5)
Do gh-pages to Git.

```
git checkout gh-pages
git add .
git commit -m "binaries for $NEW_VERSION release"
git push origin gh-pages
```

**Note**:
Expected amount of changes(+11...168), expected updates for binaries:

```
maven2/com/github/sevntu/checkstyle/sevntu-checks/1.11.0/sevntu-checks-1.11.0.jar
maven2/com/github/sevntu/checkstyle/sevntu-checks/1.11.0/sevntu-checks-1.11.0.jar.md5
maven2/com/github/sevntu/checkstyle/sevntu-checks/1.11.0/sevntu-checks-1.11.0.jar.sha1
maven2/com/github/sevntu/checkstyle/sevntu-checks/1.11.0/sevntu-checks-1.11.0.pom
maven2/com/github/sevntu/checkstyle/sevntu-checks/1.11.0/sevntu-checks-1.11.0.pom.md5
maven2/com/github/sevntu/checkstyle/sevntu-checks/1.11.0/sevntu-checks-1.11.0.pom.sha1
maven2/com/github/sevntu/checkstyle/sevntu-checks/maven-metadata.xml
maven2/com/github/sevntu/checkstyle/sevntu-checks/maven-metadata.xml.md5
maven2/com/github/sevntu/checkstyle/sevntu-checks/maven-metadata.xml.sha1
..ithub/sevntu/checkstyle/sevntu-checkstyle-idea-extension/1.11.0/sevntu-checkstyle-idea-extension-1.11.0.jar
...b/sevntu/checkstyle/sevntu-checkstyle-idea-extension/1.11.0/sevntu-checkstyle-idea-extension-1.11.0.jar.md5
.../sevntu/checkstyle/sevntu-checkstyle-idea-extension/1.11.0/sevntu-checkstyle-idea-extension-1.11.0.jar.sha1
...ithub/sevntu/checkstyle/sevntu-checkstyle-idea-extension/1.11.0/sevntu-checkstyle-idea-extension-1.11.0.pom
...b/sevntu/checkstyle/sevntu-checkstyle-idea-extension/1.11.0/sevntu-checkstyle-idea-extension-1.11.0.pom.md5
.../sevntu/checkstyle/sevntu-checkstyle-idea-extension/1.11.0/sevntu-checkstyle-idea-extension-1.11.0.pom.sha1
maven2/com/github/sevntu/checkstyle/sevntu-checkstyle-idea-extension/maven-metadata.xml
maven2/com/github/sevntu/checkstyle/sevntu-checkstyle-idea-extension/maven-metadata.xml.md5
maven2/com/github/sevntu/checkstyle/sevntu-checkstyle-idea-extension/maven-metadata.xml.sha1
sonar/sevntu-checkstyle-sonar-plugin-1.11.0.jar
update-site/artifacts.jar
update-site/content.jar
update-site/features/com.github.sevntu.checkstyle.checks.feature_1.11.0.jar
update-site/plugins/eclipsecs-sevntu-plugin_1.11.0.jar 
```

6.6)
Do release notes to git ([old example](https://github.com/sevntu-checkstyle/sevntu.checkstyle/wiki/Update-for-release-description-in-gh-pages-branch))

Github token is required:
```
Repository access
  This token has access to all repositories owned by you.
User permissions
  This token does not have any user permissions.
Repository permissions
    Read access to metadata
    Read and Write access to actions
```

run
```
GITHUB_TOKEN=$(cat ~/.m2/token-checkstyle.txt)

java -jar ~/github/checkstyle/contribution/releasenotes-builder/target/releasenotes-builder-1.0-all.jar \
  -localRepoPath ~/github/sevntu-checkstyle/sevntu.checkstyle \
  -remoteRepoPath sevntu-checkstyle/sevntu.checkstyle \
  -startRef $OLD_VERSION -releaseNumber $NEW_VERSION \
  -githubAuthToken $GITHUB_TOKEN -generateXdoc -xdocTemplate \
  ~/github/sevntu-checkstyle/sevntu.checkstyle/sevntu_xdoc_freemarker.template \
  -outputLocation ../

sed -i "/<h2> New and noteworthy<\/h2>/r ../xdoc.xml" index.html

git add index.html
git commit -m "doc: add release notes for $NEW_VERSION"

git push origin gh-pages
```

Validate rendering: https://sevntu-checkstyle.github.io/sevntu.checkstyle/

7)
Complete the remaining manually activities.

7.2) close milestone, create new - https://github.com/sevntu-checkstyle/sevntu.checkstyle/milestones

7.3) create release from tag - https://github.com/sevntu-checkstyle/sevntu.checkstyle/tags. Put a link to HTML release notes at github release notes - http://sevntu-checkstyle.github.io/sevntu.checkstyle/#1.XX.0

7.4)
recheck that jar appeared at [maven central](https://repo1.maven.org/maven2/com/github/sevntu-checkstyle/sevntu-checks/)

8) update to latest versions and make sure each of them works:

8.1)

Use commit message `config: upgrade sevntu to 1.44.1`

update sevntu version

https://github.com/checkstyle/checkstyle/edit/master/pom.xml#L204

update checkstyle version of sevntu in 

https://github.com/checkstyle/checkstyle/edit/master/pom.xml#L218
it should be the same as at 

https://github.com/sevntu-checkstyle/sevntu.checkstyle/edit/master/sevntu-checks/pom.xml#L23

8.2) update projects that use sevntu:

https://github.com/checkstyle/contribution/edit/master/checkstyle-tester/pom.xml#L16


https://github.com/checkstyle/eclipse-cs/edit/master/pom.xml#28
https://github.com/checkstyle/eclipse-cs/edit/master/net.sf.eclipsecs.target/net.sf.eclipsecs.target.target#L105


https://github.com/checkstyle/sonar-checkstyle/edit/master/pom.xml#L99

8.3) Update other configs for new version:

https://github.com/sevntu-checkstyle/checkstyle-samples/edit/master/ant-project/ivy.xml#L6 , 

https://github.com/sevntu-checkstyle/checkstyle-samples/edit/master/gradle-project/build.gradle#L16 , 

https://github.com/sevntu-checkstyle/checkstyle-samples/edit/master/maven-project/pom.xml#L16 ,

https://github.com/sevntu-checkstyle/checkstyle-samples/edit/master/maven-ant-project/pom.xml#L16 


9) create PR to Checkstyle project to use new Checks at https://github.com/checkstyle/checkstyle/blob/master/config/checkstyle_sevntu_checks.xml

10) spread news in social networks, [twitter](https://twitter.com/checkstyle_java)