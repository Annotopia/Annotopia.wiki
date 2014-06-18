It would be best to run Annotopia in root so that the URIs of the generated resources will not end up including the name of the project.

#### Deploying the war file
The **Annotopia.war** file can be dropped in the webapps directory.

#### Configuring the WAR as Root
As far as I know the configuration that works for Tomcat 7 is not working for Tomcat 6. Therefore, in order to have Annotopia working as Root, it will be necessary to rename the file **Annotopia.war**  to **ROOT.war**.