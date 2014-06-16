Once completed the [cloning script](Cloning-And-Building-Annotopia) (and making sure that Grails 2.2.1 is installed) it is sufficient to run the following:

        #!/bin/sh
        cd AnnotopiaInstance
        cd Annotopia
        grails war
        cd ..
        mv Annotopia/target/Annotopia-0.1.war ./Annotopia.war

The war file will be in the directory **AnnotopiaInstance/**