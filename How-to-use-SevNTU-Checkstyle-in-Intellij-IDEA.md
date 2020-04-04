###Table of Contents###


- [Install CheckStyle-IDEA](https://github.com/sevntu-checkstyle/sevntu.checkstyle/wiki/How-to-use-SevNTU-Checkstyle-in-Intellij-IDEA#install-checkstyle-idea)
- [Download configuration file for CheckStyle-IDEA](https://github.com/sevntu-checkstyle/sevntu.checkstyle/wiki/How-to-use-SevNTU-Checkstyle-in-Intellij-IDEA#download-configuration-file-for-checkstyle-idea)
- [Config CheckStyle-IDEA](https://github.com/sevntu-checkstyle/sevntu.checkstyle/wiki/How-to-use-SevNTU-Checkstyle-in-Intellij-IDEA#config-checkstyle-idea)
- [Config Inspections](https://github.com/sevntu-checkstyle/sevntu.checkstyle/wiki/How-to-use-SevNTU-Checkstyle-in-Intellij-IDEA#config-inspections)
- [Run CheckStyle-IDEA](https://github.com/sevntu-checkstyle/sevntu.checkstyle/wiki/How-to-use-SevNTU-Checkstyle-in-Intellij-IDEA#run-checkstyle-idea)


###Install [CheckStyle-IDEA](http://plugins.jetbrains.com/plugin/1065)###
1) Open IDE Settings: file>Settings>IDE Settings>plugins.

[[IDEA_Setting.png]]

2) Click "Browse repositories".

[[IDEA_browse_repo.png]]


3) Search "Checkstyle-idea".

[[IDEA_find_CheckStyle-idea.png]]

4) Choose plugin and click "Download and install".

[[IDEA_download_and_install.png]]

5) Wait for downloading and installing.

[[IDEA_wait_for_download.png]]

6) Reboot IDEA.

###Download configuration file for CheckStyle-IDEA###

1) Download latest sevntu-checkstyle-idea-extension-X.XX.X.jar from our [maven repo](https://repo1.maven.org/maven2/com/github/sevntu-checkstyle/sevntu-checkstyle-idea-extension/) , [github repository](https://github.com/sevntu-checkstyle/sevntu.checkstyle/tree/gh-pages/maven2/com/github/sevntu-checkstyle/sevntu-checkstyle-idea-extension).

2) Download [sevntu-checks.xml](https://raw.githubusercontent.com/sevntu-checkstyle/sevntu.checkstyle/master/sevntu-checks/sevntu-checks.xml) with all SevNTU checks with configuration settings this we use in our project ( use it only as example and adjust to your requirements)

###Config CheckStyle-IDEA###

1) Open Config CheckStyle-IDEA Settings: file>Settings>IDE Settings>CheckStyle

[[CheckStyle_settings.png]]

2) Add Third-Party checks.

[[Sevntu_checks_jar.png]]

3) Add Configuration file.
Add description and choose Configuration file.

[[Choose_sevntu_checks.png]]

Click "Next" and check that validation is ok.

[[Valide rule.png]]

4) Click "Apply" and "Ok".

###Config Inspections###

1) Open: Analyze > Inspect Code...

[[Specify_Inspection.png]]

2) In Inspection region, click on 'change inspections' button.

[[inspection_region.png]]

3) Click "add" and make your inspections profile.

[[New_inspection _profile.png]]

4) Choose all required inspections what you need.

[[Checks_what_you_need.png]]

5) Click "Apply" and "ok".

###Run CheckStyle-IDEA###

1)  Open Analyze>Inspect code...

[[Specify_Inspection.png]]

2)  Choose inspection scope and inspection profile and than click "ok".

[[Specify_inspection_scope.png]]

3)  For inspection current file open necessary file in file editor.

4)  Open Analyze>Inspect code... and choose "Current file".

[[current_file.png]]

5) As result you should have something like this:

[[Inspection_result.png]]