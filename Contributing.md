How to help make this project better...

#IntelliJ Setup
TODO

#Eclipse Setup
1. Be sure to have EGit
2. Clone project using egit
3. On working directory import existing maven projects
4. Install CheckStyle - http://eclipse-cs.sourceforge.net/downloads.html
5. Use CheckStyle by following these directions - http://eclipse-cs.sourceforge.net/basic_setup_project.html
6. Activate checkstyle on the projects your working on by right clicking on project then properties then CheckStyle. Or right click then CheckStyle then activate CheckStyle

##Eclipse Notes
1. Don't run mvn eclipse:eclipse
2. If you do run mvn eclipse:eclipse, run eclipse:clean, and then close projects and import them as maven projects. 

##Build Notes
1. mvn generate-sources gets the style working