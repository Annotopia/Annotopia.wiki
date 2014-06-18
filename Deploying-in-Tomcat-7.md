It would be best to run Annotopia in root so that the URIs of the generated resources will not end up including the name of the project.

#### Deploying the war file
The **Annotopia.war** file can be dropped in the webapps directory.

#### Configuring the WAR as Root
In order to access Annotopia at _/_ and _ROOT_ at _/ROOT_, the following few lines have to be copied in the **&lt;Host&gt;** section of **conf/server.xml**.

**:: conf/server.xml**

    <Context path="" docBase="Annotopia">
        <!-- Default set of monitored resources -->
        <WatchedResource>WEB-INF/web.xml</WatchedResource>
    </Context>
    <Context path="/ROOT" docBase="ROOT">
        <!-- Default set of monitored resources -->
        <WatchedResource>WEB-INF/web.xml</WatchedResource>
    </Context>

#### Increasing the memory
By default, Tomcat is assigned a very little PermGen memory for the running process. To avoid _java.lang.OutOfMemoryError: PermGen space_ errors, we increase the amount of memory by creating the in the **tomcat7/bin** directory **setenv.sh** file.

**:: bin/setenv.sh**

    #! /bin/sh

    # discourage address map swapping by setting Xms and Xmx to the same value
    # http://confluence.atlassian.com/display/DOC/Garbage+Collector+Performance+Issues
    export CATALINA_OPTS="$CATALINA_OPTS -Xms2048m"
    export CATALINA_OPTS="$CATALINA_OPTS -Xmx4096m"

    # Increase maximum perm size for web base applications to 4x the default amount
    # http://wiki.apache.org/tomcat/FAQ/Memoryhttp://wiki.apache.org/tomcat/FAQ/Memory
    export CATALINA_OPTS="$CATALINA_OPTS -XX:MaxPermSize=256m"

#### Configure Annotopia
In order for Annotopia to work properly, it is necessary to include the external configuration file ([Annotopia-config.properties](Annotopia-external-configuration)) in the Tomcat classpath. There is probably a better way of doing this but copying the file into the **tomcat7/lib** directory works fine.