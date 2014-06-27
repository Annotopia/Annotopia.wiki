##### Annotopia Workspace Generation Shell Script

        #!/bin/sh

        # Set location variables
        ECLIPSE_EXECUTABLE="/pathtoeclipes/STS.exe"

        # Set reusable commands
        IMPORT_CMD="$ECLIPSE_EXECUTABLE -nosplash -application org.annotopia.eclipse.ImportProject -data . -build"

        # Cloning the full Annotopia
        echo "-------------------"
        echo " Cloning Annotopia"
        echo "-------------------"
        mkdir AnnotopiaInstance
        cd AnnotopiaInstance
        git clone https://github.com/Annotopia/Annotopia.git
        git clone https://github.com/Annotopia/AtDataCruncher.git
        git clone https://github.com/Annotopia/AtSmartStorage.git
        mkdir commonsemantics
        cd commonsemantics
        git clone https://github.com/commonsemantics/CsCommons.git
        git clone https://github.com/commonsemantics/CsAgents.git
        git clone https://github.com/commonsemantics/CsUsers.git
        git clone https://github.com/commonsemantics/CsGroups
        git clone https://github.com/commonsemantics/CsSystems.git
        git clone https://github.com/commonsemantics/CsSecurityDashboard.git
        git clone https://github.com/commonsemantics/CsOauth.git
        cd ..
        cd ..

        echo "--------------------"
        echo " Importing Projects"
        echo "--------------------"
        PWD=Annotopia-directory
        $IMPORT_CMD -import $PWD/AnnotopiaInstance/commonsemantics/CsCommons -import $PWD/AnnotopiaInstance/commonsemantics/CsAgents -import $PWD/AnnotopiaInstance/commonsemantics/CsUsers -import $PWD/AnnotopiaInstance/commonsemantics/CsGroups -import $PWD/AnnotopiaInstance/commonsemantics/CsSystems -import $PWD/AnnotopiaInstance/commonsemantics/CsSecurityDashboard
        $IMPORT_CMD -import $PWD/AnnotopiaInstance/AtSmartStorage -import $PWD/AnnotopiaInstance/AtDataCruncher
$IMPORT_CMD -import $PWD/AnnotopiaInstance/Annotopia