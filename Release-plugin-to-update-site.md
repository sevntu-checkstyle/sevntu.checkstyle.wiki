OUTDATED !!! now done automatically

source of wisdom http://wiki.eclipse.org/FAQ_How_do_I_create_an_update_site_%28site.xml%29%3F

1. Clone or get all latest changes from remote repository of Plugin
```
git co git@github.com:sevntu-checkstyle/sevntu.checkstyle.git
```
or
```
git pull
```

2. Open in Eclipse, workspace "Checkstyle":
```
checkstyle
checkstyle-sevntu
eclipsecs-sevntu-plugin
eclipsecs-sevntu-plugin-feature
```

3. Clone or get all latest changes from remote repository of the Update site to different directory
```
git co git@github.com:sevntu-checkstyle/sevntu.checkstyle.git
git checkout gh-pages
```
or
```
git pull
```

4. Open in Eclipse, workspace "Checkstyle": 
```
eclipsecs-sevntu-plugin-site
```

5. eclipsecs-sevntu-plugin: update version in plugin.xml, tab "Overview".

6. eclipsecs-sevntu-plugin-feature: Tab "Overview" update version. Remove old plugin version on tab "Plugins" and add new version.
7. eclipsecs-sevntu-plugin-site: Open site.xml, tab "Site Map" press "Add feature" select new version, press "Build" for new feature version.

8. Verify that new version appear in folders "features" and "plugins"

9. commit all (two branches) changes to GitHub

Example of git history for:
```
# folder for sources
git pull
#... do changes in Eclipse
git add .
git commit -m "AbstractNameExtended was added by isopov pull request"
git push

# folder for update site
git clone git@github.com:sevntu-checkstyle/sevntu.checkstyle.git
cd sevntu.checkstyle/
git checkout gh-pages
#... do changes in Eclipse
git add .
git commit -m "AbstractNameExtended was added by isopov pull request"
git push
```