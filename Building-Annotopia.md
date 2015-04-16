Once completed the [cloning script](Cloning-And-Building-Annotopia) (and making sure that Grails 2.2.1 is installed) it is sufficient to run the following:

        #!/bin/sh
        cd AnnotopiaInstance
        cd Annotopia
        grails war
        cd ..
        mv Annotopia/target/Annotopia-0.1.war ./Annotopia.war

The war file will be in the directory **AnnotopiaInstance/**


### Note
If you encounter the following error:

    | Error Failed to resolve dependencies (Set log level to 'warn' in BuildConfig.groovy for more information):

    - org.grails.plugins:cache:1.1.1
    - org.grails.plugins:rest:0.8
    - org.grails.plugins:spring-security-core:2.0-RC2
    - org.grails.plugins:spring-security-oauth2-provider:1.0.5.2

You can resolve it by temporarily upgrading to Grails 2.4.4:
    `gvm install grails 2.4.4`

Then running the build command again (which will fail):
    `grails war`

Then reverting back to Grails 2.2.1 and rebuilding:

    gvm use grails 2.2.1
    grails war
