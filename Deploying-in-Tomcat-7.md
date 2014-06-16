It would be best to run Annotopia in root so that the URIs of the generated resources will not end up including the name of the project.

#### Deploying the war file
The Annotopia.war file can be dropped in the webapps directory.

#### Configuring the WAR as Root
In order to access Annotopia at _/_ and _ROOT_ at _/ROOT_, the following few lines have to be copied in the **&lt;Host&gt;** section of _server.xml_.

    <Context path="" docBase="Annotopia">
        <!-- Default set of monitored resources -->
        <WatchedResource>WEB-INF/web.xml</WatchedResource>
    </Context>
    <Context path="ROOT" docBase="ROOT">
        <!-- Default set of monitored resources -->
        <WatchedResource>WEB-INF/web.xml</WatchedResource>
    </Context>
